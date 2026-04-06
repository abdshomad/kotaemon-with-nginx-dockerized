# On-premise embeddings for Kotaemon

This stack uses **local embedding models** instead of Google Gemini. Kotaemon talks to [Ollama](https://ollama.com/) over the OpenAI-compatible embeddings API (`/v1/embeddings`), which matches the existing `OpenAIEmbeddings` provider configured as the **ollama** embedding backend in `flowsettings.py`.

## Recommended default: **BGE-M3**

| Model | Size | Max context | Strengths |
|-------|------|-------------|-----------|
| **BGE-M3** | ~568M | 8,192 tokens | Strong multilingual coverage, dense + sparse (“hybrid”) retrieval behavior, excellent general-purpose RAG quality. |
| Qwen3-8B | ~8B | 32k–128k tokens | Very high capacity; heavier to run purely as an embedder; better suited when you already standardize on Qwen for other tasks. |
| Nomic Embed v2 | ~137M | 8,192 tokens | Lightweight; good when VRAM or CPU budget is tight. |
| Jina v4 | ~3.8B | 8,192 tokens | Multimodal (text / image / PDF); choose when you need unified vision+text embedding. |
| MiniLM-L6 | ~22M | 512 tokens | Fastest and smallest; use only for smoke tests or very weak hardware; short context hurts long chunks. |

**Why BGE-M3 here:** For typical document QA and hybrid search in Kotaemon, BGE-M3 is the best balance of **retrieval quality**, **8192-token chunks**, **multilingual** support, and **reasonable** on-prem footprint versus MiniLM or Nomic. Jina v4 wins if multimodal embedding is required; MiniLM if latency on minimal hardware is the only constraint.

## Configuration (this repository)

Set in `.env` (see [`.env.example`](../.env.example)):

| Variable | Role |
|----------|------|
| `OPENAI_LLM_ONLY=true` | Chat goes to vLLM; embeddings are **not** sent to the same `/v1/embeddings` endpoint. |
| `USE_LOCAL_EMBEDDINGS=true` | Registers the Ollama embedding provider and makes it the **default** when combined with `OPENAI_LLM_ONLY=true`. |
| `KH_OLLAMA_URL` | Base URL for Ollama’s OpenAI-compatible API. With Compose: `http://ollama:11434/v1/`. |
| `LOCAL_MODEL_EMBEDDINGS` | Ollama model name; default in this repo is `bge-m3`. |

Optional: you can still set `GOOGLE_API_KEY` and Gemini models for embeddings, but with `USE_LOCAL_EMBEDDINGS=true` the default provider is Ollama, not Google.

## One-time: pull the model into Ollama

After `docker compose up`, pull the embedding model inside the Ollama container:

```bash
docker compose exec ollama ollama pull bge-m3
```

If you change `LOCAL_MODEL_EMBEDDINGS`, pull that tag instead (for example `nomic-embed-text`).

## GraphRAG and other consumers

Align `GRAPHRAG_EMBEDDING_MODEL` (if used) with the same model name string you use for `LOCAL_MODEL_EMBEDDINGS` so indices stay consistent.

## Switching to another model from the table

1. Set `LOCAL_MODEL_EMBEDDINGS` to the Ollama model name (library names vary; check [Ollama’s library](https://ollama.com/search) for exact tags).
2. `docker compose exec ollama ollama pull <model>`.
3. Rebuild or re-embed collections in Kotaemon if you change embedding dimension or model family.

## Operational notes

- **GPU:** The Compose file runs Ollama **without** `gpus` so vLLM can use the GPU for the chat model. You may add GPU to the `ollama` service if you want faster embedding throughput.
- **Re-indexing:** Changing the embedding model invalidates existing vector geometry; plan a full re-index for production collections.
