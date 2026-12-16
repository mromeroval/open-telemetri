# OpenTelemetry Translation Demo

A small, asynchronous translation application for exploring service boundaries and observability. A TypeScript/Express frontend accepts translation requests, a Python worker processes them, and Redis connects the services. The frontend exports traces and metrics to the OpenTelemetry Collector.

## Repository layout

- `code/frontend/` — TypeScript API server, browser UI, and frontend tests.
- `code/worker/` — Python translation worker and its tests.
- `code/compose.yml` and `code/compose.dev.yml` — application-only Compose setup.
- `compose/` — full-stack Compose files and OpenTelemetry, Prometheus, Tempo, Loki, and Grafana configuration.
- `LICENSE` — project license.

## Architecture

- **Frontend:** TypeScript, Express, and a browser UI. Provides the translation API and streams results to clients with Server-Sent Events (SSE).
- **Worker:** Python service that consumes translation jobs and uses local Argos Translate models.
- **Redis:** Stores sessions, queues jobs, and publishes completed results.
- **Observability stack:** OpenTelemetry Collector, Prometheus, Tempo, Loki, and Grafana.

For each request, the frontend creates a session and queues one job per target language. The worker consumes those jobs, translates the text, and publishes results through Redis. The frontend updates the session and sends progress events to connected browsers.

Supported target languages are Spanish (`es`), French (`fr`), and German (`de`). The source language is English (`en`).

## Run the full stack

From the repository root, start the application and observability services in development mode:

```bash
docker compose -f compose/compose.yaml -f compose/compose.dev.yaml up --build
```

The first build downloads Python dependencies and translation models and may take several minutes. The worker models are kept in a Docker volume for later runs.

Open:

- Application: <http://localhost:3001>
- Grafana: <http://localhost:3000>
- Prometheus: <http://localhost:9090>

The development Compose setup enables anonymous Grafana administrator access and publishes service ports without authentication. Use it locally only; do not expose it directly to the internet.

Stop the stack with:

```bash
docker compose -f compose/compose.yaml -f compose/compose.dev.yaml down
```

Add `--volumes` only if you also want to remove persisted Redis data and downloaded models.

## Translation API

### Submit a request

`POST /api/translate`

```json
{
  "text": "Hello, how are you?",
  "targetLanguages": ["es", "fr"]
}
```

The request must include non-empty text and one to three supported target languages. A successful request returns a session ID and queued jobs:

```json
{
  "sessionId": "uuid",
  "status": "queued",
  "jobs": [
    { "jobId": "uuid", "targetLanguage": "es", "status": "queued" },
    { "jobId": "uuid", "targetLanguage": "fr", "status": "queued" }
  ]
}
```

### Get session status

`GET /api/translate/:sessionId`

Returns the session status and per-language translation results.

### Stream progress

`GET /api/translate/:sessionId/events`

This endpoint streams `translation_complete`, `translation_error`, and `session_complete` events using SSE.

## Observability

The frontend uses OpenTelemetry automatic instrumentation and adds spans and metrics around translation requests and job queuing. It exports traces and metrics over OTLP/HTTP to the Collector. Grafana is provisioned with Prometheus, Tempo, and Loki data sources.

Application logs currently go to container output; the worker does not yet export OpenTelemetry telemetry. The Collector and Loki have a log pipeline configured, but application log export is not wired up.

## Development and tests

The Compose development setup rebuilds the frontend and worker with source mounts for hot reload.

Run the frontend tests and TypeScript build:

```bash
cd code/frontend
npm ci
npm test
npm run build
```

Run the worker tests with [uv](https://docs.astral.sh/uv/):

```bash
cd code/worker
uv sync --extra dev
uv run pytest
```

## Configuration

The services accept these environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `REDIS_HOST` | `localhost` | Redis hostname |
| `REDIS_PORT` | `6379` | Redis port |
| `PORT` | `3000` | Frontend listening port |
| `SOURCE_LANGUAGE` | `en` | Worker source language |
| `LOG_LEVEL` | `info` | Worker log level |

Compose maps the frontend to host port `3001`.
