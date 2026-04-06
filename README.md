# Kotaemon (Docker Compose)

This repository wraps [Kotaemon](https://github.com/Cinnamon/kotaemon) in a small [Docker Compose](https://docs.docker.com/compose/) stack so you can run the app locally with predictable ports and environment variables.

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

## Configuration

Copy the example environment file and edit values as needed:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `PORT` | Host and container port for the Gradio UI (default: `7860`) |

Compose reads `.env` automatically for variable substitution.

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
