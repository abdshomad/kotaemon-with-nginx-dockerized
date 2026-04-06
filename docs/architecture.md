# Architecture

This document describes how the main components connect: the Kotaemon UI, the LLM (vLLM), on-premise embeddings (Ollama, **BGE-M3** by default), optional reverse proxy (Nginx), and shared storage.

**Related:** [embeddings.md](embeddings.md) (model choice and env vars) · [README.md](../README.md) (clone, run, configuration table)

## Compose services

| Service | Image / build | Role |
|---------|----------------|------|
| `kotaemon` | Built from [`Dockerfile.kotaemon`](../Dockerfile.kotaemon) (`lite`) | Gradio UI; reads `.env` via `env_file`. Depends on `vllm` and `ollama`. |
| `vllm` | `vllm/vllm-openai:gemma4` | OpenAI-compatible chat (`/v1/chat/completions`). Uses GPU; Hugging Face cache volume `hf-cache`. |
| `ollama` | `ollama/ollama:latest` | OpenAI-compatible embeddings (`/v1/embeddings`). CPU by default in Compose so the GPU stays with vLLM; model data in `ollama-data`. |

Ports (host mapping via `.env`): Gradio `PORT` (default `7860`), vLLM `VLLM_PORT` (default `8000`), Ollama `OLLAMA_PORT` (default `11434`).

## Component diagram

```mermaid
flowchart TB
  subgraph clients["Clients"]
    Browser["Browser / user"]
  end

  subgraph edge["Edge — optional"]
    Nginx["Nginx\nreverse proxy\nTLS, routing"]
  end

  subgraph compose["Docker Compose network"]
    subgraph kotaemon_svc["Kotaemon service"]
      Gradio["Gradio web UI\nPORT → GRADIO_SERVER_PORT"]
      ChatClient["Chat / LLM\nOpenAI-compatible client"]
      EmbClient["Embeddings\nOpenAI-compatible\n→ Ollama"]
    end

    subgraph vllm_svc["vLLM service"]
      VllmAPI["OpenAI-compatible HTTP API\n/v1/chat/completions, /v1/models\n:8000"]
      GpuModel["Gemma 4 (E4B-it)\non GPU"]
    end

    subgraph ollama_svc["Ollama service"]
      OllamaAPI["OpenAI-compatible API\n/v1/embeddings\n:11434"]
      EmbModel["BGE-M3 (default)\nor LOCAL_MODEL_EMBEDDINGS"]
    end

    HFCache[("Volume: hf-cache\nHugging Face model cache")]
    OllamaVol[("Volume: ollama-data\nOllama models")]
  end

  Browser -->|"HTTP(S) — typical production"| Nginx
  Nginx -->|"proxy_pass"| Gradio
  Browser -.->|"HTTP — compose exposes\nGradio on PORT"| Gradio

  Gradio --> ChatClient
  Gradio --> EmbClient

  ChatClient -->|"OPENAI_API_BASE\n(e.g. http://vllm:8000/v1)\nchat only"| VllmAPI
  EmbClient -->|"KH_OLLAMA_URL\n(e.g. http://ollama:11434/v1/)"| OllamaAPI

  VllmAPI --> GpuModel
  VllmAPI -.->|"reads / writes"| HFCache
  OllamaAPI --> EmbModel
  OllamaAPI -.->|"reads / writes"| OllamaVol

  classDef optional fill:#fff8e6,stroke:#f57f17;
  class Nginx optional;
```

### Legend

| Path | Role |
|------|------|
| **User → Gradio** | Web UI for documents, chat, and RAG flows. |
| **User → Nginx → Gradio** | TLS and a single hostname; Nginx is **not** in the current [`docker-compose.yml`](../docker-compose.yml) but matches the repo’s “nginx dockerized” naming. |
| **Kotaemon → vLLM** | Chat via OpenAI-compatible API (`OPENAI_CHAT_MODEL`, etc.). With `OPENAI_LLM_ONLY=true`, only chat uses vLLM; embeddings are **not** sent to `/v1/embeddings` there. |
| **Kotaemon → Ollama** | Embeddings when `USE_LOCAL_EMBEDDINGS=true` (`LOCAL_MODEL_EMBEDDINGS`, typically `bge-m3`). Optional: Gemini embeddings via `LCGoogleEmbeddings` if you disable local default and configure `GOOGLE_API_KEY` (see [embeddings.md](embeddings.md)). |
| **vLLM ↔ hf-cache** | Model weights and tokenizer assets cached in the named volume. |
| **Ollama ↔ ollama-data** | Pulled Ollama models (e.g. `bge-m3`) persist here. |

## Request flow (simplified)

```mermaid
sequenceDiagram
  participant U as User
  participant K as Kotaemon / Gradio
  participant V as vLLM
  participant O as Ollama

  U->>K: Page load, chat, indexing UI
  K->>V: POST /v1/chat/completions (LLM)
  V-->>K: Stream / JSON reply
  K->>O: POST /v1/embeddings (index / retrieval)
  O-->>K: Vectors
  K-->>U: UI updates
```
