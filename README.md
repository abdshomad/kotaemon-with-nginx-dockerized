# Kotaemon (Docker Compose)

This repository wraps [Kotaemon](https://github.com/Cinnamon/kotaemon) in a small [Docker Compose](https://docs.docker.com/compose/) stack so you can run the app locally with predictable ports and environment variables.

**Docs:** [Architecture](docs/architecture.md) (services, diagrams) · [Embeddings](docs/embeddings.md) (BGE-M3, Ollama, env vars)

## Stack overview

Three services run together:

1. **kotaemon** — Gradio UI (builds from this repo’s `Dockerfile.kotaemon`).
2. **vllm** — OpenAI-compatible **chat** (e.g. Gemma 4 on GPU).
3. **ollama** — OpenAI-compatible **embeddings** (default **BGE-M3** on CPU so vLLM keeps the GPU).

Chat targets `OPENAI_API_BASE` (vLLM). Embeddings use `KH_OLLAMA_URL` (Ollama) when `USE_LOCAL_EMBEDDINGS=true` and `OPENAI_LLM_ONLY=true`. Details: [docs/architecture.md](docs/architecture.md).

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with the Compose plugin (`docker compose`)
- [Git](https://git-scm.com/)

## Clone the repository

Kotaemon is included as a Git submodule. Clone with submodules so the `kotaemon/` directory is populated:

```bash
git clone --recurse-submodules https://github.com/abdshomad/kotaemon-with-nginx-dockerized
cd kotaemon-with-nginx-dockerized
```

If you already cloned without `--recurse-submodules`, initialize the submodule:

```bash
git submodule update --init --recursive
```

## Kotaemon patches (submodule stays upstream)

Docker builds use [`Dockerfile.kotaemon`](Dockerfile.kotaemon) at the **repository root** with build `context: .` (see [`docker-compose.yml`](docker-compose.yml)). The [`kotaemon/`](kotaemon/) directory is the **unmodified** [Cinnamon/kotaemon](https://github.com/Cinnamon/kotaemon) submodule. Customizations (vLLM-related `flowsettings`, optional Google embedding fallback in `LCGoogleEmbeddings`, local Ollama embeddings via `USE_LOCAL_EMBEDDINGS`, etc.) live as unified diffs under [`patches/`](patches/), mainly [`patches/kotaemon-dockerized.patch`](patches/kotaemon-dockerized.patch). During `docker compose build`, that patch is applied with `patch -p1` after the submodule tree is copied into the image and **before** `uv sync`.

To refresh the patch after editing a clean submodule checkout:

```bash
cd kotaemon
# make edits, then:
git diff > ../patches/kotaemon-dockerized.patch
cd .. && git -C kotaemon checkout -- .
patch -p1 --dry-run -d kotaemon < patches/kotaemon-dockerized.patch
```

When you **bump the submodule** to a new upstream commit, re-apply your edits (or merge the patch); if the patch fails to apply, regenerate it from a resolved tree.

## Configuration

Copy the example environment file and edit values as needed:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `PORT` | Host and container port for the Gradio UI (default: `7860`; also passed as `GRADIO_SERVER_PORT` in Compose). |
| `VLLM_PORT` | Host port mapped to the vLLM OpenAI-compatible server (default: `8000`). |
| `OLLAMA_PORT` | Host port mapped to Ollama (default: `11434`). |
| `OPENAI_API_BASE`, `OPENAI_API_KEY`, `OPENAI_CHAT_MODEL`, `OPENAI_LLM_ONLY` | OpenAI-compatible **chat** (e.g. vLLM at `http://vllm:8000/v1`). Set `OPENAI_LLM_ONLY=true` when the server is chat-only so embeddings are not sent to the same `/v1/embeddings`. |
| `USE_LOCAL_EMBEDDINGS`, `KH_OLLAMA_URL`, `LOCAL_MODEL_EMBEDDINGS` | On-premise **embeddings** via Ollama (default model **BGE-M3**). In Compose, `KH_OLLAMA_URL` is typically `http://ollama:11434/v1/`. See [`docs/embeddings.md`](docs/embeddings.md). |
| `GOOGLE_API_KEY` (optional) | Use only if you switch to Gemini embeddings instead of local Ollama; see [`docs/embeddings.md`](docs/embeddings.md). |
| `GOOGLE_EMBEDDINGS_MODEL`, `GOOGLE_EMBEDDINGS_FALLBACK_MODEL` | Optional Gemini embedding models when not using `USE_LOCAL_EMBEDDINGS=true`. |

Optional GraphRAG-related lines in [`.env.example`](.env.example) (`GRAPHRAG_*`) should stay aligned with your chat and embedding backends.

Compose reads `.env` for variable substitution (ports, etc.). The `kotaemon` service also loads the same file as `env_file`, so Kotaemon sees `OPENAI_*`, `USE_LOCAL_EMBEDDINGS`, `KH_OLLAMA_URL`, and related variables at runtime.

### Embeddings

On-premise **BGE-M3** via Ollama is the default (see [`docs/embeddings.md`](docs/embeddings.md)). After the first `docker compose up`, pull the model once:

```bash
docker compose exec ollama ollama pull bge-m3
```

Optional Gemini embedding settings remain in the patch if you prefer a cloud provider.

## Run

Build and start the stack:

```bash
docker compose up --build
```

Detach with `-d` if you want containers in the background:

```bash
docker compose up --build -d
```

Open the UI in your browser at `http://localhost:<PORT>` (for example `http://localhost:7860` when using the default port).

Stop the stack with `Ctrl+C` in the foreground, or:

```bash
docker compose down
```

## Upstream documentation

For Kotaemon features, models, and application settings, see the [Kotaemon repository](https://github.com/Cinnamon/kotaemon).
