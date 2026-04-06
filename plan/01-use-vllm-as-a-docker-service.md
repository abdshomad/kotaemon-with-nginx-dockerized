---
name: vLLM Gemma4 + Gemini Embed2
overview: Add a vLLM OpenAI-compatible service for Gemma 4 chat, wire Kotaemon’s OpenAI-compatible LLM client to it, and use Google’s Gemini Embedding 2 via the existing `LCGoogleEmbeddings` path with `GOOGLE_API_KEY`—with explicit handling so default embeddings do not call vLLM.
todos:
  - id: compose-vllm
    content: Add vllm service (image gemma4, GPU/shm/HF cache, serve google/gemma-4-*) and network link to kotaemon
    status: completed
  - id: env-kotaemon
    content: Pass OPENAI_* and GOOGLE_* into kotaemon via env_file/environment; document root .env.example
    status: completed
  - id: decouple-embeddings
    content: Implement OPENAI_LLM-only or GOOGLE_EMBEDDINGS_MODEL config in flowsettings to avoid vLLM /embeddings and point Google block at Gemini Embedding 2
    status: completed
  - id: verify
    content: Smoke-test vLLM /v1/models and Kotaemon chat + Google embedding index
    status: pending
isProject: false
---

# vLLM (Gemma 4) + Gemini Embedding 2 for Kotaemon

## Current stack

- [docker-compose.yml](docker-compose.yml) defines only the `kotaemon` service; it does **not** pass a root `.env` into the container (only `GRADIO_SERVER_PORT` / `GRADIO_SERVER_NAME`). The image bakes [kotaemon/.env.example](kotaemon/.env.example) as `/app/.env` at build time ([kotaemon/Dockerfile](kotaemon/Dockerfile)), so API-related env vars must be supplied via `**env_file` / `environment` in Compose** or a **mounted `.env`** for runtime changes without rebuild.
- Kotaemon already supports:
  - **Chat**: OpenAI-compatible API via `kotaemon.llms.ChatOpenAI` with `OPENAI_API_BASE`, `OPENAI_API_KEY`, `OPENAI_CHAT_MODEL` ([kotaemon/flowsettings.py](kotaemon/flowsettings.py) ~148–160).
  - **Embeddings (Google)**: `kotaemon.embeddings.LCGoogleEmbeddings` → `langchain_google_genai.GoogleGenerativeAIEmbeddings` with `model` + `google_api_key` ([kotaemon/libs/kotaemon/kotaemon/embeddings/langchain_based.py](kotaemon/libs/kotaemon/kotaemon/embeddings/langchain_based.py) ~224–256).
- **Important constraint**: The same `if OPENAI_API_KEY:` block registers **both** `KH_LLMS["openai"]` and `KH_EMBEDDINGS["openai"]`, both using `OPENAI_API_BASE` ([flowsettings.py](kotaemon/flowsettings.py) ~148–173). If `OPENAI_API_BASE` points at vLLM, the default **OpenAI embedding** provider will call vLLM’s `/v1/embeddings`, which is wrong for a Gemma 4 chat deployment (and may error or behave unexpectedly). The plan must **decouple** chat (vLLM) from embeddings (Gemini API).

```mermaid
flowchart LR
  subgraph kotaemon [Kotaemon]
    Chat[ChatOpenAI]
    Emb[LCGoogleEmbeddings]
  end
  vLLM[vLLM OpenAI server]
  Gemini[Google Gemini API]
  Chat -->|HTTP v1 chat completions| vLLM
  Emb -->|Generative Language embed| Gemini
```

## Chosen Gemma 4 variant: **NVIDIA L40** (single GPU)

Your **GPU 0: NVIDIA L40** has **48 GB** VRAM. Per the [vLLM Gemma 4 supported-models table](https://docs.vllm.ai/projects/recipes/en/latest/Google/Gemma4.html), in **BF16**:

| Variant | Min VRAM (BF16, 1 GPU) | Fits one L40? |
|--------|-------------------------|---------------|
| `google/gemma-4-E2B-it` | 24 GB+ | Yes |
| `google/gemma-4-E4B-it` | 24 GB+ | Yes (recommended) |
| `google/gemma-4-31B-it` | 80 GB | No (BF16 on one GPU) |
| `google/gemma-4-26B-A4B-it` (MoE) | 80 GB | No (BF16 on one GPU) |

**Recommendation for this machine:** use **`google/gemma-4-E4B-it`**.

- Stronger than E2B with the same single-GPU memory class; 48 GB leaves headroom for KV cache and typical multimodal overhead if you enable vision later.
- **Alternative:** `google/gemma-4-E2B-it` if you want lower latency / maximum throughput and can accept a smaller model.

Set vLLM `--model google/gemma-4-E4B-it` and Kotaemon `OPENAI_CHAT_MODEL=google/gemma-4-E4B-it` to match. Tune `--max-model-len` to your workload (e.g. 8192–32768); lowering it saves VRAM for KV cache.

**Note:** Running **31B** or **26B-A4B** on one L40 would require **quantization** or **extra GPUs** (the doc’s BF16 row assumes 80 GB)—out of scope unless you add that explicitly later.

## 1. Add a `vllm` Docker service

Follow the [vLLM Gemma 4 recipe](https://docs.vllm.ai/projects/recipes/en/latest/Google/Gemma4.html):

- **Image**: `vllm/vllm-openai:gemma4` (CUDA 12.9) or `vllm/vllm-openai:gemma4-cu130` if your host stack requires CUDA 13.0; adjust to match your NVIDIA driver/CUDA.
- **Runtime**: `deploy.resources.reservations.devices` with `nvidia` GPU(s), large `**shm_size`** (e.g. 16G as in the docs), `ipc: host` if you mirror upstream examples, and a volume for `**HF_HOME` / Hugging Face cache** so the model is not re-downloaded every run.
- **Command** (for **this** deployment use **`google/gemma-4-E4B-it`** on L40; see section above):
  - `vllm serve google/gemma-4-E4B-it` with `--max-model-len` tuned to workload (up to 131072 per docs; start lower if you hit OOM).
  - Expose `**--host 0.0.0.0 --port 8000`** so other containers can reach `http://vllm:8000/v1`.
  - Optional flags from the doc for your workload: `--gpu-memory-utilization 0.90`, `--limit-mm-per-prompt image=0,audio=0` for text-only, `--async-scheduling`, etc.

Place the service in [docker-compose.yml](docker-compose.yml) on the **same Compose network** as `kotaemon` (default bridge network is fine).

## 2. Wire Kotaemon LLM to vLLM

Set these for the **Kotaemon** container (via `environment` or `env_file`):


| Variable            | Purpose                                                                                                                       |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `OPENAI_API_BASE`   | `http://vllm:8000/v1` (Docker DNS name `vllm`)                                                                                |
| `OPENAI_API_KEY`    | Any non-empty placeholder vLLM accepts (e.g. `EMPTY`), **not** the literal `<YOUR_OPENAI_KEY>` so the OpenAI block is enabled |
| `OPENAI_CHAT_MODEL` | Must match the vLLM `--model` id, e.g. `google/gemma-4-E4B-it`                                                                |


**Do not** rely on OpenAI embeddings when `OPENAI_API_BASE` is vLLM—see step 3.

## 3. Embeddings: Gemini Embedding 2 (Google API)

- Set `**GOOGLE_API_KEY`** to a valid [Google AI Studio](https://aistudio.google.com/app/apikey) key (or equivalent for your Google AI setup).
- **Model ID**: Use the identifier from [Gemini API embeddings documentation](https://ai.google.dev/gemini-api/docs/embeddings) for *Gemini Embedding 2* (preview names such as `gemini-embedding-2-preview` appear in current Google docs; LangChain’s `GoogleGenerativeAIEmbeddings` typically accepts the `models/...` form—confirm the exact string in the doc when you implement). Today [flowsettings.py](kotaemon/flowsettings.py) hardcodes `models/text-embedding-004` for `KH_EMBEDDINGS["google"]` (~285–291).

**Recommended small code change** (optional but avoids editing Python for every deploy):

- In [kotaemon/flowsettings.py](kotaemon/flowsettings.py), set the Google embedding `model` from `config("GOOGLE_EMBEDDINGS_MODEL", default="models/text-embedding-004")` (or default to the Embedding 2 preview id once confirmed), and document `GOOGLE_EMBEDDINGS_MODEL` in [kotaemon/.env.example](kotaemon/.env.example).

**Decouple OpenAI embeddings from vLLM** (pick one):

- **A – Minimal config (no Python change)**: Register only what you need by **not** setting a generic `OPENAI_API_KEY` that enables the combined block, and instead add a **dedicated** OpenAI-compatible LLM entry—*not supported by stock flowsettings without duplication*, so this is awkward.
- **B – Small, targeted flowsettings change (recommended)**: Add an env flag, e.g. `OPENAI_LLM_ONLY=true`, that **registers `KH_LLMS["openai"]` but skips `KH_EMBEDDINGS["openai"]`** when you are pointing `OPENAI_API_BASE` at vLLM. Then set `**KH_EMBEDDINGS["google"]**` `default: True` when `GOOGLE_API_KEY` is valid and OpenAI embeddings are skipped—so new indexes default to Gemini Embedding 2.
- **C – Alternative**: Separate `OPENAI_CHAT_BASE` vs `OPENAI_EMBEDDINGS_BASE` (larger change; only needed if you wanted OpenAI-hosted embeddings alongside a custom chat base).

After implementation, in the UI ensure **File Collection** uses the **Google** embedding model (if defaults are not auto-set).

## 4. Compose and `.env` hygiene

- Add `**env_file: .env`** (or list) to the `kotaemon` service so variables like `OPENAI_*`, `GOOGLE_*`, and optional new flags are loaded at runtime without rebuilding.
- Extend **root** [.env.example](.env.example) with documented placeholders for vLLM URL, chat model id, `GOOGLE_API_KEY`, and `GOOGLE_EMBEDDINGS_MODEL`.
- If you use **GraphRAG** env vars ([kotaemon/.env.example](kotaemon/.env.example)), align `GRAPHRAG_`* with the same LLM/embedding backends to avoid mixed OpenAI/vLLM confusion.

## 5. Verification

- From the host: `curl http://localhost:<mapped-vllm-port>/v1/models` (if you publish the port) or `docker compose exec kotaemon curl -s http://vllm:8000/v1/models`.
- Kotaemon: send a chat with the configured OpenAI-compatible LLM; index a small file with the Google embedding model and run a retrieval query.

## Out of scope / optional follow-ups

- **Gemma 4 variant** for this host is fixed in-plan: **`google/gemma-4-E4B-it`** on L40 (E2B optional for speed). Larger checkpoints need more VRAM or quantization.
- **Multimodal** (images/audio): requires vLLM `--limit-mm-per-prompt` and Kotaemon/UI support; text-only remains the simplest first milestone.

## Implementation (done in repo)

- **Compose**: `vllm` uses `vllm/vllm-openai:gemma4`, `google/gemma-4-E4B-it`, `shm_size` 16G, `ipc: host`, GPU, Hugging Face cache volume, port `${VLLM_PORT:-8000}:8000`. `kotaemon` has `env_file: .env`, `depends_on: vllm`.
- **Env**: Root [.env.example](/.env.example) documents `OPENAI_*`, `OPENAI_LLM_ONLY`, `GOOGLE_*`, `VLLM_PORT`; [kotaemon/.env.example](/kotaemon/.env.example) documents `OPENAI_LLM_ONLY` and `GOOGLE_EMBEDDINGS_MODEL`.
- **flowsettings**: `OPENAI_LLM_ONLY` skips `KH_EMBEDDINGS["openai"]`; `GOOGLE_EMBEDDINGS_MODEL` configures `LCGoogleEmbeddings`; `google_embedding_default` prefers Google when OpenAI embeddings are skipped and `GOOGLE_API_KEY` is set.
- **Verify (manual)**: After the stack is healthy, run `curl -s http://localhost:8000/v1/models` (or from inside Kotaemon: `curl -s http://vllm:8000/v1/models`), set `GOOGLE_API_KEY` in `.env`, then test chat and a small indexed file with the Google embedding provider.

