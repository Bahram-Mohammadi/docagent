# DocAgent

**An agentic, multimodal research assistant that answers multi-step questions across PDFs, slides and scans, with cited and highlighted evidence. Runs fully on your own GPU.**

![CI](https://github.com/Bahram-Mohammadi/docagent/actions/workflows/ci.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)

> **Status:** 🚧 v0.1 (multimodal RAG baseline) in progress. Done so far: project tooling and CI, the API service with health and readiness endpoints, its Docker image, a Docker Compose stack with Qdrant and PostgreSQL that is smoke-tested in CI, PDF page rendering with safety limits and caching, and a documents API that uploads PDFs and stores their rendered pages on a Docker volume.

<!-- Add a 15-second demo GIF here once the UI exists. -->

## Results

Results are added as each version is released. Every number is reproducible from `eval/`.

| Version | System | Custom multi-doc acc. | ChartQA acc. | Recall@5 | p95 latency |
| --- | --- | --- | --- | --- | --- |
| v0.1 | Single-pass multimodal RAG | – | – | – | – |
| v0.2 | Agent (planner + tools) | – | – | – | – |
| v0.3 | Agent + verifier + abstention | – | – | – | – |

## What it does

Ask a question such as *"Compare the revenue growth of Company A and Company B over the last three years using the charts in their annual reports."* DocAgent:

1. **Plans** the steps needed to answer it
2. **Searches** pages with vision-native (ColQwen2) and text (BGE-M3) retrieval
3. **Reads** charts and tables, zooming into page regions with a vision-language model
4. **Calculates** in an isolated, network-less sandbox
5. **Verifies** every claim against its evidence, and abstains when evidence is weak
6. **Answers** with citations and highlighted evidence boxes

## Architecture

| Service | Role | GPU | Available |
| --- | --- | --- | --- |
| `api` | FastAPI + LangGraph agent | No | ✅ health, readiness and document upload |
| `qdrant` | Vector database | No | ✅ |
| `postgres` | Document state and the parsing queue (ADR-011) | No | ✅ running; not used by the API yet |
| `ui` | Chat, live agent trace, document viewer | No | – |
| `vlm` | vLLM serving Qwen2.5-VL | Yes | – |
| `retriever` | ColQwen2 + BGE-M3 embeddings and search | Yes | – |
| `mcp_tools` | MCP tool servers (search, chart, table, zoom) | No | – |
| `sandbox` | Locked-down Python executor | No | – |
| `langfuse` | Tracing, tokens, cost (optional) | No | – |

## Quickstart (development)

Requirements: Python 3.12, [uv](https://docs.astral.sh/uv/), Git. On Windows, work inside WSL2.

```bash
git clone https://github.com/Bahram-Mohammadi/docagent.git
cd docagent
cp .env.example .env
chmod 600 .env   # .env will hold secrets: readable by you only
make setup       # install dependencies + pre-commit hooks
make check       # lint, type check, tests
```

Before running the services, set the required password in `.env` (Compose refuses to start without it):

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)" >> .env
```

This appends a random password without showing it on screen or in your shell history. If `.env` already has an empty `POSTGRES_PASSWORD=` line from `.env.example`, delete that line first, so the variable is defined only once.

Run `make` on its own to list every available command. To run the services, see [Run with Docker Compose](#run-with-docker-compose).

## Run with Docker Compose

Requirements: [Docker](https://docs.docker.com/get-docker/) with the Compose plugin. On Windows, use Docker Desktop with WSL integration enabled for your distribution.

**1. Start the stack:**

```bash
make up
```

This builds the API image, starts Qdrant, PostgreSQL and the API, and returns once every service reports healthy. The API starts only after Qdrant is healthy. The first run also downloads the Qdrant and PostgreSQL images.

**2. Open the services:**

| URL | What it shows |
| --- | --- |
| <http://127.0.0.1:8000/health> | Liveness: `200` while the API process is running |
| <http://127.0.0.1:8000/ready> | Readiness: `200` when every dependency is reachable, otherwise `503` with a per-dependency `checks` map |
| <http://127.0.0.1:8000/documents> | Upload PDFs (`POST`) and fetch their rendered pages (`GET`); see [Upload a document](#upload-a-document) |
| <http://127.0.0.1:8000/docs> | Interactive API documentation |
| <http://127.0.0.1:6333/dashboard> | Qdrant web dashboard |

If Qdrant goes down, `/ready` returns `503` while `/health` stays `200`. The API keeps running and recovers by itself as soon as Qdrant is back.

Ports are bound to `127.0.0.1`, so nothing is reachable from other machines. This matters because Qdrant runs without authentication in development.

PostgreSQL publishes no port at all: the services reach it over the Compose network. To inspect the database, open `psql` inside its container: `docker compose exec postgres psql -U docagent_owner -d docagent`.

**3. Everyday commands:**

| Command | What it does |
| --- | --- |
| `make ps` | List services and their health, including stopped ones |
| `make logs` | Follow the logs of all services (`make logs SERVICE=api` for one) |
| `make down` | Stop and remove the containers. **All data is kept.** |
| `make reset` | Stop everything and **delete all data: the Qdrant index, the PostgreSQL database and rendered pages** (asks for confirmation) |
| `make smoke` | Run the end-to-end smoke test (see [Testing](#testing)) |

Data lives in three named Docker volumes, so it survives `make down` and image rebuilds: Qdrant's index in `docagent_qdrant_data`, the PostgreSQL database in `docagent_postgres_data`, and rendered PDF pages in `docagent_pages_data`. See ADR-005 in [docs/decisions.md](docs/decisions.md) for why named volumes are used rather than folders in the repository.

Without `make`, the equivalent commands are:

```bash
docker compose up -d --build --wait   # start
docker compose down                   # stop, keep data
docker compose down -v                # stop, delete data
```

### API container only

To run the API image on its own, without Qdrant:

```bash
make docker-build
make docker-run
make docker-stop
```

In this mode `/health` returns `200`, but `/ready` returns `503`, because there is no Qdrant to reach. PostgreSQL is not started either. Uploads work, but their pages are stored inside the container and are lost when it is removed, because no volume is mounted.

## Upload a document

With the stack running (`make up`), upload a PDF:

```bash
curl -i -F "file=@report.pdf" http://127.0.0.1:8000/documents
```

The response describes the rendered pages:

```json
{"doc_id": "3f5a…", "dpi": 144, "page_count": 12,
 "pages": [{"page_number": 1, "width": 1191, "height": 1684}, …]}
```

| Status | Meaning |
| --- | --- |
| `201 Created` | A new document was rendered. The `Location` header gives its URL. |
| `200 OK` | This exact file was uploaded before. The saved result is returned without rendering again. |
| `413 Content Too Large` | The file is larger than `MAX_UPLOAD_BYTES`. |
| `422 Unprocessable Content` | The file is not a usable PDF: it cannot be opened, has more than `MAX_PAGES` pages, or has a page too large to render. |

The document ID is the SHA-256 hash of the file's content, so uploading the same file again is always safe. Fetch a document's pages later with:

```bash
curl http://127.0.0.1:8000/documents/<doc_id>
```

Rendering runs while the request waits, one document at a time. Large documents can take a while; see ADR-009 in [docs/decisions.md](docs/decisions.md) for this trade-off and the plan for background jobs.

### Configuration

Settings are read from environment variables or `.env` (see `.env.example`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | none (required) | Password for the PostgreSQL owner account. Generate it with `openssl rand -hex 32`; Compose will not start without it. |
| `PAGES_DIR` | `data/pages` | Where rendered pages are stored. The Docker image sets `/data/pages`, the mounted volume. |
| `MAX_UPLOAD_BYTES` | `52428800` (50 MB) | Largest accepted upload |
| `RENDER_DPI` | `144` | Resolution of the page images (1 to 600) |
| `MAX_PAGES` | `500` | Largest accepted page count |

Invalid values stop the service at startup with a clear error. When running the API outside Docker, rendered pages go to `data/pages/`, which Git ignores.

## Testing

| Layer | Command | What it covers | Needs |
| --- | --- | --- | --- |
| Unit | `make test` | Routes, readiness logic, settings, upload saving and PDF page rendering, with external services replaced by fakes | Python only |
| Smoke | `make smoke` | The real stack: builds the image, starts every service, stops and restarts Qdrant, uploads PDFs, and replaces the API container to check that rendered pages persist | Docker |

`make check` runs linting, type checking and the unit tests. The unit tests generate their PDFs during the test run. The smoke test uses one small committed file, `tests/fixtures/sample.pdf`, so its document ID is the same on every run. The smoke test uses its own Compose project (`docagent-smoke`) with a randomly generated database password, and deletes everything it created when it finishes, so your development data is never touched. Stop your development stack first (`make down`), because both use the same ports.

CI runs both layers on every pull request: the `check` job runs `make lint`, `make typecheck` and `make test`, and the `docker` job builds the image and runs `make smoke`. Tests marked `gpu` are excluded from both.

## Security

Known risks and the controls in place are recorded in [docs/security.md](docs/security.md). DocAgent is a development project: it has no authentication yet and must not be exposed to a network until the risks marked **Before exposure** are addressed.

## Project structure

```text
packages/docagent_core/   shared library: settings, schemas, clients, document ingestion
services/                 one folder per container (api, retriever, mcp_tools, sandbox, ui)
training/                 LoRA fine-tuning of the chart reader
eval/                     benchmarks, metrics, ablations
scripts/                  developer and CI scripts (smoke test)
tests/                    unit tests; tests/fixtures/ holds small files for the smoke test
docs/                     architecture, design decisions, security, evaluation report
```

## Development workflow

- `main` is protected; every change goes through a pull request with green CI (`check` and `docker`).
- Pull requests are squash-merged, so each commit on `main` is one reviewed change.
- Branch names: `feat/...`, `fix/...`, `docs/...`, `chore/...`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/).
- Design decisions are recorded in [docs/decisions.md](docs/decisions.md).
- The repository is a uv workspace (ADR-012): each package and service has its own `pyproject.toml`. Add a dependency to the package that uses it, for example `uv add --package docagent-api <name>`, never to the root.
- Never commit secrets. They belong in `.env`, which Git ignores; see the conventions in [docs/security.md](docs/security.md).

## Roadmap

- [ ] **v0.1** Multimodal RAG baseline: ingestion, two retrieval pipelines, vLLM answers, evaluation
- [ ] **v0.2** Agent: MCP tool servers, LangGraph planner/executor, ablation vs. v0.1
- [ ] **v0.3** Trustworthy agent: verifier, calibrated abstention, sandbox, injection defence, LoRA chart reader
- [ ] **v1.0** UI, tracing, image releases on GHCR, docs, demo

## License

[MIT](LICENSE)
