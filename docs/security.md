# Security

This document records DocAgent's security posture: the controls in place, and the known risks that are not yet addressed. It is updated whenever a step adds a control or reveals a risk, so no known risk is left undocumented.

DocAgent is in development and runs on a single machine, with every port bound to `127.0.0.1`. Several risks below are acceptable for that setting but must be fixed before the service is reachable from a network. Those are marked **Before exposure**.

Last reviewed: 2026-12-03

## Controls in place

| Area | Control | Where |
| --- | --- | --- |
| Containers | The API runs as a non-root user (uid 10001). Its code is owned by root and read-only to it; the only writable path is `/data/pages`. | `services/api/Dockerfile` |
| Containers | Minimal base image (`python:3.12-slim`), multi-stage build, no compilers or development tools in the runtime image. | ADR-004 |
| Network | Every published port is bound to `127.0.0.1`. PostgreSQL publishes no port at all. | `docker-compose.yml` |
| Uploads | Files are streamed to disk in chunks with a size limit (`MAX_UPLOAD_BYTES`), so memory use does not grow with the upload. | `uploads.py` |
| Uploads | The client's filename is never used for storage; the document ID is the SHA-256 of the content. | ADR-009 |
| Uploads | Document IDs are validated as 64 lowercase hex characters before they are used in a path, in the API and again in the library, which prevents path traversal. | `render.py`, `documents.py` |
| Rendering | PDFs are rejected before rendering if they have more than `MAX_PAGES` pages or a page larger than 50 million pixels, which limits decompression bombs. | ADR-008 |
| Rendering | Partial uploads and renders are always removed; a failed render leaves no files behind. | ADR-008, ADR-009 |
| Errors | Clients receive status codes and short messages. Stack traces and server paths go only to the container logs. | API |
| Secrets | Secrets are typed `SecretStr` and hidden in logs and `repr`. `.env` is ignored by Git and excluded from Docker images. | `config.py`, `.gitignore`, `.dockerignore` |
| Secrets | Pre-commit runs gitleaks and `detect-private-key` on every commit. | `.pre-commit-config.yaml` |
| Secrets | `.env.example` leaves required passwords empty, and Compose refuses to start without them, so no default password can reach a deployment. | `docker-compose.yml` |
| Database | Connections from other containers must authenticate with `scram-sha-256`; `trust` (no password) is never configured for them. Connections from inside the PostgreSQL container (Unix socket and its own loopback address) are trusted by the image's defaults, which requires `docker exec` access, already root-equivalent on the host (see S-16). Checked by connecting from a separate container without a password, which is refused (`fe_sendauth: no password supplied`). | `pg_hba.conf` (official image defaults) |
| Supply chain | Every Python dependency is pinned in `uv.lock`, and images install with `--frozen`. CI fails if the lock file is out of date. | ADR-001 |
| Supply chain | The PostgreSQL image is pinned by digest. | `docker-compose.yml` |
| Licences | Dependencies are chosen to avoid licences that conflict with MIT (AGPL rejected). | ADR-008, ADR-010 |

## Open risks

| ID | Risk | Impact | Current mitigation | Planned fix | When |
| --- | --- | --- | --- | --- | --- |
| S-01 | The API has no authentication. Anyone who can reach it can upload and read documents. | Unauthorised access, and abuse of CPU and storage | Bound to `127.0.0.1` | Authentication (API keys or OAuth2/OIDC) and per-user ownership of documents | **Before exposure** |
| S-02 | No request-body limit in front of the API. Starlette receives the whole body before the size check runs. | Bandwidth and temporary-disk exhaustion | Bound to `127.0.0.1`; the app still refuses to process oversized files | A reverse proxy with a body limit (for example nginx `client_max_body_size`) | **Before exposure** |
| S-03 | No rate limiting. Each upload costs rendering time and, after Step 6, minutes of parsing. | Denial of service | Bound to `127.0.0.1` | Rate limits per client, and a cap on queued documents | **Before exposure** |
| S-04 | The application will connect to PostgreSQL. Connecting as the superuser would turn any SQL injection or leaked password into full control of the database. | Data loss or theft | Not yet connected | A least-privilege `docagent_app` role with only the permissions it needs; the superuser is used for migrations only | Step 6, D3 |
| S-05 | SQL is written by hand (ADR-011), so building queries from strings would allow SQL injection. | Data loss or theft | Not yet written | Parameterised queries only, never string formatting, with tests | Step 6 |
| S-06 | Qdrant runs without authentication, and its port is published (on `127.0.0.1`) for the dashboard. | Unauthorised access to the vector index | Bound to `127.0.0.1` | An API key, and no published port by default | **Before exposure** |
| S-07 | The Python, uv and Qdrant images are pinned by tag, not by digest. A tag can be re-pointed to a different image. | A changed image enters builds without review | Specific version tags | Digest pinning, with automated update PRs (Dependabot or Renovate) | Next security pass |
| S-08 | No vulnerability scanning of images or dependencies. | Known vulnerabilities go unnoticed | Minimal images and pinned versions | pip-audit (or `uv` audit tooling) and Trivy in CI; Dependabot alerts | Next security pass |
| S-09 | PostgreSQL is pinned to 19.0, the first release of its major version. | Missing security fixes from later minor releases | Pinned by digest | Move to the latest 19.x minor release as each is published | Ongoing |
| S-10 | No TLS between services. | Traffic readable by anyone with access to the Docker network | One host and a private Docker network | TLS with certificate verification (`sslmode=verify-full`) for any managed or remote database | Before multi-host deployment |
| S-11 | Secrets are passed as environment variables, which anyone with Docker access can read with `docker inspect`. | Secret disclosure | Docker access is already equivalent to root on the host | Docker or Compose secrets (the image's `POSTGRES_PASSWORD_FILE`), or a platform secret manager, in deployment | **Before exposure** |
| S-12 | Uploaded PDFs are untrusted input to PDFium and, after Step 6, to Docling. A parser vulnerability could be exploited by a crafted file. | Code execution inside the container | Rendering and parsing limits; non-root containers; parsing isolated in its own container (ADR-010) | Keep pypdfium2 and Docling up to date (S-08); give the worker memory, CPU and time limits and no network access | Step 6, worker |
| S-13 | Uploaded documents and rendered pages are kept indefinitely, with no way to delete them. | Retention of personal information beyond need (Australian Privacy Principle 11) | Local development only | A delete endpoint, retention rules, and documented data handling | Before real documents |
| S-14 | Data volumes are not encrypted by DocAgent. | Disclosure if the disk is stolen | Host-level disk encryption, if enabled | Rely on encrypted storage provided by the platform in deployment, and document it | Deployment |
| S-15 | Answering will use a hosted model through OpenRouter (planned). Document content would leave Australia, and retrieved documents could carry prompt-injection instructions. | Cross-border disclosure (APP 8); manipulated answers | Not yet implemented | Public documents only with hosted models; injection defences and evaluation (planned differentiator) | Steps 9 and 12 |
| S-16 | PostgreSQL trusts connections from inside its own container (socket and loopback). | Anyone with `docker exec` access connects as the superuser without a password | `docker exec` access already equals root on the host | For deployment, initialise with `POSTGRES_INITDB_ARGS="--auth-local=scram-sha-256 --auth-host=scram-sha-256"`, or use a managed database | **Before exposure** |

## Conventions

- Real secrets never go into Git. Locally they live in `.env` (mode `600`); in CI, in GitHub Actions secrets; in deployment, in the platform's secret store.
- Throwaway credentials, such as the smoke test's database password, are generated randomly on each run rather than written into the repository.
- Passwords are generated (`openssl rand -hex 32`), never invented, and never passed on a command line.
- New dependencies are checked for licence compatibility and maintenance before they are added.
- Every step reviews its own security impact and updates this document.
- When a check disproves a statement in this document, every place that repeats it is corrected, not only the place being edited.
