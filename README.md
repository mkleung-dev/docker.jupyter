# Jupyter Base Notebook Docker Setup

This folder runs Jupyter Base Notebook using Docker Compose.

## What This Provides

- Jupyter Base Notebook service running on port `8888`
- Persistent notebook and data storage via Docker volume
- One command interface via `Makefile`
- Optional environment-based customization via `.env`

## Prerequisites

- Docker Engine and Docker Compose plugin installed
- GNU Make installed (`make --version`)

## Quick Start

1. Copy env template (optional but recommended):

```bash
cp .env.example .env
```

2. Start Jupyter:

```bash
make run
```

3. Open the app:

- http://localhost:8888

## Commands

Run this to see all commands:

```bash
make help
```

Main commands:

- `make setup` : Prepare environment defaults and validate Docker availability
- `make run` : Start container in background
- `make stop` : Stop running container
- `make restart` : Restart container
- `make update` : Pull latest image and recreate container
- `make logs` : Follow logs
- `make status` : Show container status
- `make delete` : Remove container, network, and volume (destructive)

## Configuration

Create `.env` from template and adjust as needed:

```bash
cp .env.example .env
```

Supported variables:

- `CONTAINER_NAME` (default: `jupyter`)
- `IMAGE` (default: `jupyter/base-notebook:latest`)
- `HOST_PORT` (default: `8888`)
- `CONTAINER_PORT` (default: `8888`)
- `DATA_VOLUME` (default: `jupyter-data`)
- `RESTART_POLICY` (default: `unless-stopped`)

## Data Persistence

Jupyter notebooks and data are stored in Docker volume `jupyter-data` by default and mounted into `/home/jovyan/work`.

## Delete / Reset

To remove everything (including persistent data):

```bash
make delete
```

This operation is destructive and asks for explicit confirmation.

## Troubleshooting

1. Port already in use:

- Change `HOST_PORT` in `.env`, then run `make restart`.

2. Container not starting:

- Check logs with `make logs`.
- Check status with `make status`.

3. Docker permission issue:

- Ensure your user can run Docker commands without sudo.
