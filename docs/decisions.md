# Design decisions

One short record per decision. Write it when you decide, not afterwards.
Interviewers ask "why did you choose X?", and these records are your answers.

Template:

```
## ADR-NNN: <title>
- Date: 2026-11-01 (consequences updated 2026-11-26)
- Context: what problem or constraint forced a choice
- Options: what you considered
- Decision: what you chose
- Consequences: what gets easier, what gets harder
```

---

## ADR-001: uv for Python dependency management
- Date: 2026-10-22
- Context: several services share code; installs must be fast and reproducible in Docker and CI.
- Options: pip + requirements.txt, Poetry, uv.
- Decision: uv with a committed `uv.lock`.
- Consequences: fast, reproducible installs and one tool for Python versions too. Contributors need uv installed.

## ADR-002: One shared settings module (`docagent_core.config`)
- Date: 2026-10-22
- Context: every service needs model URLs, retrieval settings and secrets.
- Options: read `os.environ` in each service; a shared pydantic-settings class.
- Decision: a typed `Settings` class read from environment variables or `.env`.
- Consequences: invalid config fails at startup with a clear error; secrets are hidden in logs.

## ADR-003: One root package for all services (for now)
- Date: 2026-10-23 (consequences updated 2026-11-17)
- Context: the API is the first service in `services/`. More will follow (retriever, MCP tools, sandbox, UI) with very different dependencies: the retriever needs PyTorch and GPU libraries, while the API and sandbox need only light web libraries. We have to decide how the Python code of several services is packaged and installed.
- Options:
  1. One `pyproject.toml` at the repo root that installs everything, with each service's code in `services/<name>/<package>/`.
  2. A uv workspace: one `pyproject.toml` per service plus `docagent_core` as a shared package, each installed separately.
- Decision: option 1 while the API is the only service. It needs no extra setup and keeps one lock file, which lets us focus on building features first.
- Consequences:
  - Easier: one `uv sync`, one lock file, one CI job.
  - Harder: only `docagent_core` is installed, so tools do not find `services/api` on their own. Five settings point at it: pytest `pythonpath`, mypy `mypy_path`, ruff `src`, coverage `source`, and Pyright `extraPaths` (the type checker behind VS Code). Each new service adds another entry to all five. Anything outside these tools, such as `python -c "import docagent_api"`, needs `PYTHONPATH=services/api`.
  - Harder: every Docker image would install every dependency, so the small API image would carry the retriever's GPU libraries.
  - Revisit when the second service (the retriever) is added: split into a uv workspace so each image installs only what it needs and the five path settings can be removed.

## ADR-004: python:3.12-slim as the base image, with Python 3.12 everywhere
- Date: 2026-10-25
- Context: the API needs a Docker image, and later services (retriever, training) will add ML libraries with compiled code such as NumPy and PyTorch. The base image decides image size, security exposure, how easily those libraries install, and how easy the container is to debug. Until now CI tested Python 3.11 while development used 3.12, so tests did not cover the version we would ship.
- Options:
  1. `python:3.12` (full Debian): every tool and compiler included, but around 1 GB and many packages that are never used at runtime, each a possible security issue.
  2. `python:3.12-slim` (minimal Debian): a fraction of the size of the full image, uses glibc so pre-built Python wheels install directly, and keeps a shell for debugging; no compilers.
  3. `python:3.12-alpine`: the smallest, but uses musl instead of glibc. Many ML packages, PyTorch included, publish no musl wheels, so they would have to compile from source or could not be installed at all.
  4. Distroless Python: very small with almost nothing to attack, but no shell or package manager, which makes debugging hard while the system is still being built.
- Decision: `python:3.12-slim`, pinned to a specific version tag, for all Python services. It is the smallest option on which the ML packages we need install from pre-built wheels without extra work.
- Consequences:
  - Easier: small images that are quick to pull; standard wheels install as-is; `docker exec` into a shell works for debugging.
  - Harder: there are no compilers, so a package without a pre-built wheel needs build tools installed in the builder stage only (the multi-stage build keeps them out of the final image).
  - Python 3.12 is now used for local development, CI (changed in PR #3) and the image, so tests run on the version we ship (dev/prod parity). `requires-python` was narrowed to 3.12, which also removed the `tomli` backport from `uv.lock`.
  - GPU services may need an NVIDIA CUDA base image instead; that will be a separate decision when the retriever is containerised.
  - Revisit when Python 3.13 is supported by all our ML dependencies, or if image size or security scans become a problem (distroless then becomes attractive).

## ADR-005: A named Docker volume for Qdrant's data
- Date: 2026-11-01
- Context: Qdrant stores its collections on disk, and that data must survive container restarts, image upgrades and `docker compose down`. Development happens in WSL2 with Docker Desktop, where Docker runs in its own Linux VM, separate from both Windows and the WSL distribution. Docker Compose offers two ways to give a container persistent storage.
- Options:
  1. A bind mount of a folder in the repository (for example `./data/qdrant:/qdrant/storage`): the files are visible and easy to inspect, but they live in the working tree.
  2. A named volume (`qdrant_data:/qdrant/storage`) that Docker creates and manages.
  3. No persistence: the data disappears with the container. That is acceptable for tests, but means re-indexing every document after each restart.
- Decision: a named volume, `qdrant_data`, declared in `docker-compose.yml`.
- Consequences:
  - Easier: no file ownership problems. A bind mount exposes host files with host user IDs, which often do not match the user inside the container, so writes fail or the files end up owned by root on the host. A new named volume takes the ownership of the image's own directory, so Qdrant can write to it immediately.
  - Easier: faster disk access. The volume lives inside Docker's VM, next to the container. A bind mount has to cross into that VM, which is slower, and much slower still from a Windows path such as `/mnt/c/...`.
  - Easier: the database files are out of reach of tools that work on the repository (`git clean -fdx`, editor indexers, file watchers, backup or sync tools), so none of them can corrupt or delete them by accident.
  - Easier: portable. Nothing has to be created on the host first, and the same `docker-compose.yml` works on any machine.
  - Harder: the files are not visible in the project folder. To inspect or back them up, mount the volume in a throwaway container, e.g. `docker run --rm -v docagent_qdrant_data:/data -v "$PWD":/backup busybox tar czf /backup/qdrant.tgz -C /data .`. For a consistent backup of a running database, Qdrant's snapshot API is the better tool.
  - Harder: `docker compose down -v` deletes the volume. Plain `make down` keeps it; the only command that deletes it is `make reset`, which asks for confirmation first. The smoke test uses its own Compose project, so it gets its own volume (`docagent-smoke_qdrant_data`) and never touches development data.
  - Revisit for a real deployment, where storage would be a managed volume (for example a Kubernetes PersistentVolumeClaim) or a hosted Qdrant, or if data ever needs to be shared directly with tools on the host.
  - Since Step 5, the API's rendered pages use a second named volume, `pages_data:/data/pages`, for the same reasons. The image creates `/data/pages` owned by the app user (uid 10001), so a new volume is writable without extra steps. `make reset` deletes rendered pages along with Qdrant's data; both can be rebuilt by uploading the documents again.

## ADR-006: Separate liveness (`/health`) and readiness (`/ready`) endpoints
- Date: 2026-11-01
- Context: the API depends on Qdrant now, and later on the VLM and retriever services. Orchestrators (Docker health checks, Kubernetes probes, load balancers) need two different answers: whether the process is alive, and whether it can serve requests right now. They act on these answers in different ways: a failed liveness check means the container gets restarted, while a failed readiness check means no traffic is sent to it.
- Options:
  1. One `/health` endpoint that also checks every dependency.
  2. `/health` for liveness only, plus `/ready` that checks dependencies.
  3. No dependency checks at all, letting requests fail when a dependency is down.
- Decision: option 2. The Dockerfile `HEALTHCHECK` calls `/health`. `/ready` returns `200`, or `503` with a per-dependency `checks` map. Each check uses a short timeout (2 s) and never raises: connection errors, timeouts and error status codes all count as "not ready". The checker is injected through a FastAPI dependency, so tests can replace it.
- Consequences:
  - Easier: a Qdrant outage does not restart the API. With option 1, every replica would be restarted in a loop that cannot fix a database outage.
  - Easier: recovery is automatic, because the check runs on every request. The smoke test proves this: `/ready` goes back to `200` after Qdrant restarts, without restarting the API.
  - Easier: diagnosis. The `checks` map shows which dependency is down, and each new dependency adds one entry without changing the response schema.
  - Harder: the two endpoints must keep their different meanings. A test (`test_health_stays_ok_when_qdrant_is_not_ready`) fails if someone adds dependency checks to `/health`.
  - Harder: every `/ready` request makes a network call to each dependency. That is cheap now, but with frequent probes and several dependencies the results may need short caching.
  - Note: Compose's `depends_on` only controls startup order, and nothing in Compose routes traffic based on `/ready`. Its full value appears behind a load balancer or in Kubernetes.

## ADR-007: A Docker Compose smoke test as the integration test layer
- Date: 2026-11-01
- Context: the unit tests replace Qdrant with fakes at two levels (the checker, and httpx's transport). They cannot show that the real parts work together: Compose DNS (`qdrant:6333`), environment variables, the Dockerfile, health-check ordering, and Qdrant's actual `/readyz` endpoint. That check has to run on GitHub's free runners, which have no GPU.
- Options:
  1. Manual checks only, before each merge.
  2. pytest integration tests that start a Qdrant container with testcontainers and call `is_qdrant_ready` against it.
  3. A shell script that starts the real Compose stack, makes Qdrant fail and recover, and checks the API's responses.
- Decision: option 3, as `scripts/smoke.sh` and `make smoke`, run by the CI `docker` job on every pull request. It uses a separate Compose project (`docagent-smoke`), always cleans up through a `trap`, prints container logs if a check fails, and has timeouts on every wait.
- Consequences:
  - Easier: one test covers the whole stack, including the image and the Compose file. The same command runs locally and in CI. A Qdrant upgrade that breaks `/readyz` is caught before it is merged.
  - Easier: no new Python dependency, and the unit tests stay fast and work offline.
  - Harder: it is slower (around 30 s including the build), and a failure shows that something broke, not exactly what. The unit tests and printed logs narrow it down.
  - Harder: it uses the same ports as the development stack, so the development stack must be stopped first (`make down`). The script is written in Bash, not Python.
  - Revisit when the retriever starts writing to and querying Qdrant: query behaviour needs container-backed integration tests (option 2), because fakes cannot reproduce it faithfully.

## ADR-008: pypdfium2 for rendering PDF pages, in `docagent_core/ingestion/`
- Date: 2026-11-02 (consequences updated 2026-11-03 and 2026-11-05 after implementation and review)
- Context: both retrieval pipelines start from page images (ColQwen2 embeds whole pages), and the vision-language model reads charts and tables from images, so every uploaded PDF must be rendered to one image per page. The project is MIT-licensed and offered as a network service, so dependency licences matter. Installs must be reproducible across local development, CI and Docker images (ADR-001, ADR-004). Uploaded PDFs come from untrusted users, so rendering must not be a way to exhaust memory or disk. The code also needs a home: ADR-003 keeps one root package, and only `docagent_core` is built and installed.
- Options:
  1. PyMuPDF (MuPDF engine): fast, with a rich API and good text extraction, installed as a pip wheel. Licensed under AGPL-3.0, whose network clause requires the complete source of any program built on it to be offered under AGPL to its network users. That would override the project's MIT terms for anyone deploying it, and many companies do not allow AGPL dependencies. A commercial licence exists, but is not an option for an open project.
  2. pdf2image with Poppler: an MIT-licensed wrapper that runs Poppler's `pdftoppm` program for each conversion. Poppler is a system package, so it must be installed with `apt` in the Dockerfile, in CI and on every developer machine, and its version cannot be pinned in `uv.lock`. Each conversion starts a separate process and passes data through temporary files.
  3. pypdfium2 (PDFium, the PDF engine in Chrome): Apache-2.0/BSD licensed, distributed as pip wheels that contain the compiled engine, and runs inside the Python process. Docling, planned for layout and table parsing, also uses pypdfium2.
- Decision: pypdfium2, with Pillow to save the rendered pages as PNG. Both are runtime dependencies. The code lives in a `docagent_core/ingestion/` subpackage rather than a top-level `ingestion/` folder. `render_pdf` renders at 144 DPI by default into `<output_dir>/<doc_id>/page-NNNN.png`, where `doc_id` is the SHA-256 hash of the file's content.
- Consequences:
  - Easier: no licence conflict, so the project stays freely usable and deployable under MIT.
  - Easier: one `uv add`, with the exact version pinned in `uv.lock`, so rendering is identical on laptops, in CI and in images. No `apt` packages, Dockerfile changes or extra CI steps.
  - Easier: one PDF engine across the pipeline. The pages we render come from the same engine Docling uses for parsing, so page geometry matches when evidence boxes are drawn later.
  - Easier: as a `docagent_core` subpackage, the code is already covered by the wheel build, mypy, coverage and the Dockerfile's `COPY docagent_core/`, so no configuration changes are needed. The API (`POST /documents`) and later services can import it.
  - Easier: rendering is idempotent, and a failed render leaves nothing behind. Pages are written to a temporary folder inside the output directory and moved into place only after every page succeeds. A `manifest.json`, written last, marks a document as complete, so a repeated request reuses the saved result (see cache validation below).
  - Easier: page paths are stored relative to the output directory, so saved results stay valid when the folder is moved or mounted somewhere else (for example inside a container).
  - Harder: the API is lower-level than PyMuPDF. Documents, pages and bitmaps must be opened and closed explicitly, so each is released in a `try`/`finally` by the code that created it.
  - Harder: text extraction is basic compared with PyMuPDF. This is acceptable because Docling handles text, layout and tables.
  - Harder: pypdfium2 ships no type information, so a mypy override treats it as `Any`. All pypdfium2 calls stay inside `render.py`, and its typed results (`RenderedPage`, `RenderedDocument`) are the checked boundary for the rest of the code.
  - Harder: the document ID is a hash of the file's bytes, so only exact copies are recognised as duplicates. A re-exported or re-saved copy of the same document usually differs (for example in embedded timestamps), gets a new ID and is rendered again. Recognising near-duplicates would need a comparison of extracted text or page images.
  - Cache validation: a saved result is reused only if its manifest parses, matches the document and DPI, and every page image it lists exists. Otherwise the document is re-rendered. Image contents are not verified, so a corrupted PNG with the right name is still trusted.
  - Safe replacement: a re-render (a different DPI, or missing images) moves the old folder aside, moves the new one into place, and only then deletes the old one. If the swap fails, the old render is restored. A crash between the two renames can leave a `.old-*` or `.tmp-*` folder. No data is lost, and a startup clean-up can remove them later.
  - Concurrency: PDFium is not thread-safe, so pages must never be rendered from several threads in one process at once. The API serializes rendering with a process-wide lock (ADR-009, planned); if rendering becomes a bottleneck, use separate processes, not threads. Two processes rendering the same new PDF at once would make the second request fail even though the render exists. Revisit (accept a valid existing manifest, or add a file lock) before running several API workers.
  - Security: `render_pdf` rejects files that cannot be opened as PDFs, files with more than `max_pages` pages (default 500), and pages that would exceed 50 million pixels at the requested DPI. The page size is checked from its declared dimensions before rendering, so an oversized or decompression-bomb PDF is refused before any memory is spent on it. All three raise `InvalidPDFError`, so callers can reject bad uploads without depending on pypdfium2.
  - Argument checks: `render_pdf` rejects a non-positive `dpi` or `max_pages` with `ValueError`, a caller error, kept separate from `InvalidPDFError`, a bad file. The API maps only `InvalidPDFError` to a client error.
  - Revisit if rendering quality or speed proves inadequate on the evaluation documents, or when ADR-003's workspace split happens with the retriever, at which point ingestion may become its own package.


## ADR-009: Render uploads synchronously, behind a process-wide lock
- Date: 2026-11-26
- Context: `POST /documents` must turn an uploaded PDF into page images (ADR-008). Rendering is blocking CPU and disk work that can take from a fraction of a second to minutes for a 500-page document. PDFium is not thread-safe, so two renders must never run at once in one process, even for different PDFs. FastAPI runs `async def` routes on the event loop and plain `def` routes in a thread pool, where several can run at the same time. Uploads come from untrusted clients, and Starlette receives the whole request body before the route runs.
- Options:
  1. An `async def` route that renders directly: rendering would block the event loop, so the whole server, `/health` included, would stop responding during a render, and Docker would restart a healthy container.
  2. A `def` route that renders in the request, with one `threading.Lock` around rendering for the whole process.
  3. Background jobs: return `202 Accepted` with a job URL straight away, render in separate worker processes, and let the client poll for the result. This needs a queue, workers, job-status storage and a polling API.
  4. A process pool per request: renders could run in parallel safely, but process start-up, passing files between processes, and shutting the pool down add complexity without a measured need.
- Decision: option 2. The route saves the upload with a size limit into a per-request staging folder inside `pages_dir`, takes the lock, computes the document ID, returns the existing render if there is one (`200`), and otherwise renders it (`201` with `Location`). The staging folder is deleted in every case. `GET /documents/{doc_id}` reads the manifest without taking the lock.
- Consequences:
  - Easier: one request gives the final answer, with no job state to store or poll. Errors are immediate and specific: `413` for a file over `max_upload_bytes`, `422` for a file that is not a usable PDF.
  - Easier: uploads are idempotent. The document ID is the content hash, so a retried upload returns the same document with `200` instead of rendering it again.
  - Easier: the lock is held for the hash, the lookup and the render together, so two uploads of the same new PDF cannot both render it; the second waits and gets `200`.
  - Harder: only one render runs at a time in each process. A large document makes other uploads wait, and a long render can exceed a client's or proxy's timeout.
  - Harder: the lock does not work across processes. Several uvicorn workers or replicas would each render independently, which is safe for PDFium but can make a request fail when two processes finish the same document (see ADR-008, concurrency).
  - Harder: the size limit is enforced while the upload is copied, not while it is received. Starlette has already stored the whole body in a temporary file by then, so a huge request still uses the server's bandwidth and temporary disk space. A real deployment needs a request-body limit in front of the app (for example nginx `client_max_body_size`).
  - Harder: `GET` does not wait for a render in progress. During the brief folder swap of a re-render it can return `404`; a retry succeeds.
  - Note: the original PDF is not kept after rendering, because nothing reads it yet. Step 6 (parsing with Docling) needs it and will decide where originals are stored.
  - Note: a process killed mid-request can leave a folder in `<pages_dir>/.uploads/`. Nothing reads these folders, and a startup clean-up can remove them later.
  - Revisit (option 3) when renders regularly take longer than a client should wait, when several users upload at once, or before running more than one API worker. Add the request-body limit when the API is deployed behind a reverse proxy.

## ADR-010: Docling for parsing PDFs, in a separate worker
- Date: 2026-11-30
- Context: rendering (ADR-008) gives page images, but text retrieval and citations need the text of each page with its structure (headings, paragraphs, tables, captions), in reading order, with a page number and a bounding box for every item. A time-boxed spike ran Docling on three documents (a 144-page PhD thesis and two conference papers of 19 and 8 pages) on a CPU-only machine, in a temporary environment outside the project. Findings:
  - Quality: every results table checked was extracted exactly, including two-level headers and rows that wrap in the PDF, and each table was linked to its caption. Reading order, headings and the bibliography were correct. Running headers and page numbers were labelled as such and kept out of the body text. Every item had a page number and a bounding box, in PDF coordinates (points, origin at the bottom left).
  - Problems: all equations were dropped (`formula-not-decoded`); contents pages, lists of figures and forms produced false tables (14 of the thesis's 29); a review copy's margin line numbers came out as 1,000 body-text items; hyphens in compound words split across lines were lost ("state-ofthe-art"). Text inside charts is not extracted.
  - Speed: 2.6–3.6 s per page after the models are loaded, varying by about 20% between runs of the same file. Model loading took 7–12 s per process, on the first conversion (loading is lazy). The first download of the models took about 280 s.
  - Memory: peak 2.3–2.5 GiB for the papers and 5.3 GiB for the thesis, so it grows with document size.
  - Size: PyTorch from PyPI on Linux is the CUDA build (`2.15.0+cu132`): about 5.8 GB of packages, mostly GPU libraries that a CPU-only machine cannot use. The models add about 0.5 GB.
  - Limitation of the spike: only academic documents were tested, not the reports DocAgent targets (annual reports, government publications).
- Options:
  1. pypdfium2's text extraction (already a dependency): fast and light, but returns plain text per page with no tables, headings or reading order. On the spike's pages, table rows came out as runs of numbers with the column structure lost.
  2. PyMuPDF: good extraction, but AGPL-3.0, rejected for the same reason as in ADR-008.
  3. Other open-source parsers, such as Marker or Unstructured: Marker's licence (GPL code, with restrictions on its model weights) conflicts with an MIT project. Unstructured is Apache-2.0 but was not measured; adopting it would need its own spike.
  4. A cloud service, such as Azure Document Intelligence or Amazon Textract: strong table extraction, but a cost per page, a network dependency, and document content leaving Australia, which a deployment handling personal information must account for under APP 8 of the Privacy Act.
  5. Docling (MIT), with its layout and table-structure models, running on CPU.
- Decision: option 5, with these choices for how it runs:
  - Parsing runs in a separate worker service, not in the API. The worker loads the models once at startup, processes one document at a time, and takes jobs that the API creates after an upload. How jobs are queued and tracked is decided in ADR-011.
  - The worker uses PyTorch's CPU-only build, from PyTorch's own package index. GPU services (the retriever) will use CUDA builds in their own images.
  - The models are downloaded when the worker image is built, so the worker starts without internet access and every container runs the same model version.
  - The parser's output is cleaned before indexing: margin line numbers and other repeated margin text are removed, and tables are marked when they look like contents pages rather than data.
- Consequences:
  - Easier: structured output (headings, paragraphs, tables with captions) with exact table values, which is what retrieval and cited answers need.
  - Easier: every item has a page number and a bounding box, so citations can point to a page and evidence boxes can be drawn.
  - Easier: the API image stays small and its memory use stays predictable. A worker that runs out of memory does not take the API, or `/health`, down with it.
  - Easier: an MIT parser keeps the project freely usable, and documents never leave the machine.
  - Harder: parsing is no longer part of the upload request, so the API must report a document's state (uploaded, parsing, parsed, failed). That is the change ADR-009 said would come "when renders regularly take longer than a client should wait".
  - Harder: the worker is the second Python service, which is ADR-003's condition for splitting into a uv workspace: the API must not install PyTorch, and the worker must install the CPU build. That split comes before the worker.
  - Harder: the worker needs a large memory allowance (at least 8 GB for documents of a few hundred pages), and peak memory grows with page count. Before release, measure a document near `MAX_PAGES`, and either lower the limit for parsing or process long documents in page batches.
  - Harder: equations are lost and text inside charts is not extracted. Charts are read later by the vision-language model from the page images. Docling's optional formula recognition can be measured if equations turn out to matter for the evaluation documents.
  - Harder: bounding boxes use PDF coordinates, while page images use pixels with the origin at the top left. Drawing an evidence box needs a conversion (flip the vertical axis with the page height, then scale by DPI / 72), covered by its own tests.
  - Harder: the worker image is large (PyTorch plus about 0.5 GB of models), and the models' licences must be checked on their model pages before a release, not only Docling's own MIT licence.
  - Note: quality was measured on academic documents only. Report-style documents (financial tables across pages, dense statistical tables) are checked when the evaluation set is built.
  - Revisit if quality on the evaluation documents is poor, if parsing is too slow for the expected volume (a GPU worker would be the first thing to try), or if the memory needed for long documents is too high.

## ADR-011: PostgreSQL for document state and the parsing queue
- Date: 2026-12-01
- Context: ADR-010 moves parsing into a separate worker, because it takes minutes and several GiB of memory per document. The API and the worker are separate processes in separate containers, so they need a shared, durable record of every document: its state (waiting, being parsed, parsed, failed), how many times parsing has been tried and why it last failed, the original filename (which exists only in the upload request and is needed later for display), and when it was uploaded and last changed. The record must survive a restart of the whole stack. Both processes change it, sometimes at the same moment, and the worker must be able to ask "which document is next?". The render manifest from ADR-008 cannot serve this purpose: separate processes cannot safely read, change and write the same file, finding the next document would mean opening every manifest, and the manifest's job is to mark a finished render. The design also has to handle a worker that crashes partway through a document, and a document that makes parsing fail every time.
- Options:
  1. An in-memory queue inside the API: the worker is a separate process and cannot see it, and every waiting job is lost on restart.
  2. Job files on the shared volume, claimed by renaming: no new service, but it only works while both containers share one disk, and retries, crash recovery and status queries would all be written by hand. Document state would still need a store of its own.
  3. Redis with a task library (for example RQ, arq or Celery): widely used, with retries built in, but it adds two new components and still leaves document state without a durable home, because Redis needs extra configuration to keep data across restarts.
  4. A PostgreSQL table that holds each document's state and serves as the queue: one new service for both needs, durable by default, and the standard `FOR UPDATE SKIP LOCKED` pattern lets workers claim jobs safely.
- Decision: option 4.
  - States: `pending`, `parsing`, `parsed` and `failed`. Allowed transitions: a new upload starts as `pending`; a worker moves it to `parsing`; parsing ends in `parsed`, or goes back to `pending` after a retryable error or an expired claim, or ends in `failed` after a permanent error or when the attempt limit is reached; `failed` goes back to `pending` only by a deliberate retry, which resets the attempt count; `parsed` goes back to `pending` only by a deliberate re-parse. Any other transition is a bug and is refused.
  - Rendering stays in the upload request (ADR-009), so a file that cannot be opened as a PDF is rejected with `422` and never reaches the queue. A new upload returns `202 Accepted` with a `Location` header and the document's current status. A repeat upload of the same file returns `200` with that document's current status. Clients poll `GET /documents/{doc_id}` until the status is `parsed` or `failed`.
  - Claiming: one atomic `UPDATE … RETURNING` statement selects the oldest claimable document with `FOR UPDATE SKIP LOCKED`, sets it to `parsing`, increases its attempt count, and stores a deadline (`claimed_until`) and a random claim token. A document is claimable when it is `pending`, or when it is `parsing` and its deadline has passed, so the worker that looks for work also recovers documents left behind by a crashed worker. The database transaction lasts only for the claim, never for the whole parse.
  - The claim lasts long enough for the document's size: a fixed margin plus a time per page well above the measured 2.6–3.6 s. When parsing finishes, the worker saves the result only if the row still carries its claim token; otherwise its claim expired, another worker has taken the document, and the result is discarded.
  - Errors are classified: transient errors (for example the process being stopped) return the document to `pending` while attempts remain; errors that will recur on the same file mark it `failed` immediately. The error message is stored with the document.
  - Schema changes are Alembic migrations, written as plain SQL and run by a one-off `migrate` service in Compose before the API and the worker start.
  - Runtime access uses psycopg 3 with plain SQL and a connection pool, with rows mapped into Pydantic models. Alembic's dependency on SQLAlchemy is used for migrations only.
  - The connection is configured by one setting, `DATABASE_URL`, typed as `SecretStr`. In Compose the password comes from `.env`. PostgreSQL runs from a pinned image version, with its data in a named volume (ADR-005) and its port bound to `127.0.0.1`.
  - Tests that depend on database behaviour (claiming, expiry, the token check, and two connections claiming at the same moment) run against a real PostgreSQL started with testcontainers. They are marked `postgres`; locally they are skipped with a clear message when Docker is unavailable, and in CI a skip is a failure. The state-transition rules and the lease calculation are tested without a database.
- Consequences:
  - Easier: one durable store answers both "what happened to this document?" and "what should the worker do next?". Waiting work survives restarts, and the API can report every document's state.
  - Easier: claiming is safe with any number of workers, and a crashed worker's document is retried automatically, with no separate clean-up process.
  - Easier: bad files are still rejected immediately at upload, so the worker only receives documents that open.
  - Easier: the important queries are visible SQL that can be read alongside PostgreSQL's documentation and checked directly with `psql`.
  - Harder: a new service to run, configure and secure, with migrations, a password and a volume. The smoke test and CI must start it too.
  - Harder: the upload contract changes from `201` to `202` for new documents. There are no clients yet, but the change is listed in the changelog.
  - Harder: SQL lives in Python strings, so mistakes surface in tests rather than in type checks. The real-PostgreSQL tests exist for this reason, and Alembic cannot generate migrations automatically without SQLAlchemy models, so each migration is written by hand.
  - Harder: a claim sized by page count means a crashed worker's document waits until its deadline passes, which can be most of an hour for a document near `MAX_PAGES`.
  - Harder: if a worker's claim expires while it is still working, two workers parse the same document. The claim token keeps the result correct, but the work is wasted.
  - Harder: rendering a very large PDF still happens during the upload request.
  - Revisit with a heartbeat (a short claim that the worker extends while it works) when crash recovery must be faster or documents get longer; with SQLAlchemy Core if the schema grows to many related tables with routine queries; and by moving rendering into the worker if large uploads take too long.

## ADR-012: A uv workspace with one package per service
- Date: 2026-12-01
- Status: Accepted
- Supersedes: ADR-003
- Context: ADR-003 kept all Python code in one root package while the API was the only service, and named the trigger for revisiting that: the second service. The parsing worker (ADR-010) is that service. It needs Docling, PyTorch and about 0.5 GB of models, roughly 6 GB in total, while the API needs only light web libraries. With one root package, every image installs every dependency, so the API image would carry the worker's PyTorch. ADR-003 also listed a running cost: only `docagent_core` was installed, so five tool settings (pytest `pythonpath`, mypy `mypy_path`, ruff `src`, coverage `source` and Pyright `extraPaths`) had to point at `services/api`, with another entry needed for every new service.
- Options:
  1. Keep one root package: no restructuring, but the API image grows by several GB and the path settings keep multiplying.
  2. A uv workspace whose root is also the `docagent-core` package: fewer files move, but the root `pyproject.toml` would hold the workspace definition, the shared library's dependencies and the repository's tool settings at once, so its dependency list would look like the whole project's.
  3. A uv workspace with a root that defines only the workspace (a virtual root), and one member package per folder: `packages/docagent_core/`, `services/api/`, and later `services/worker/`.
  4. Separate repositories, or separate lock files per service: complete isolation, but shared code would need publishing or copying, and versions could drift between services.
- Decision: option 3.
  - The root `pyproject.toml` defines the workspace members, the development tools (the `dev` group) and the settings for ruff, mypy, pytest, coverage and Pyright. It has no dependencies of its own.
  - Each member has its own `pyproject.toml` listing only what it uses: `docagent-core` (settings, rendering, and later parsing models and database access), `docagent-api` (FastAPI, uvicorn, python-multipart, httpx, and `docagent-core`), and later `docagent-worker` (Docling, PyTorch's CPU build, and `docagent-core`).
  - The library moves from `docagent_core/` to `packages/docagent_core/docagent_core/`. Import names do not change, so no code or tests change.
  - One `uv.lock` covers the whole workspace, so a shared dependency has the same version in every service.
  - Development installs every member, editable, with `uv sync --all-packages`. Every member is then an installed package, so pytest's `pythonpath` and Pyright's `extraPaths` are removed, and coverage keeps listing package names. Two settings still name each member: ruff's `known-first-party` (ruff classifies imports by name, not by what is installed) and mypy's `files` (mypy checks source folders, not installed copies).
  - Each image installs only its own package and what it depends on, with `uv sync --frozen --no-dev --no-editable --package <name>`.
- Consequences:
  - Easier: each image contains only what its service uses. The API image does not grow when the worker adds PyTorch, which keeps builds, pulls and CI fast and leaves fewer packages to patch.
  - Easier: tools find every package because it is installed. Adding a service means two lines in the root `pyproject.toml` (its name for ruff, its folder for mypy) plus one workspace member, instead of five path settings.
  - Easier: each `pyproject.toml` documents exactly what its service depends on, so an unexpected dependency shows up in review.
  - Easier: one lock file keeps shared dependencies at the same version everywhere, which a set of separate lock files would not guarantee.
  - Harder: more files to maintain (one `pyproject.toml` per member), and a dependency must be added to the right member (`uv add --package <name> ...`), not to the root.
  - Harder: each Dockerfile copies the root `pyproject.toml`, `uv.lock` and every workspace member's `pyproject.toml` before installing, because uv reads the whole workspace definition. It installs third-party dependencies with `--no-install-workspace` first, so code changes do not invalidate that layer, then the members it needs.
  - Harder: one lock file means one resolved version of each package across the workspace. The worker will use PyTorch's CPU build, and the future GPU retriever needs a CUDA build from a different package index. uv can record both only if they are declared as conflicting, and one environment can never contain both, so the development environment would install one or the other. Decide when the retriever is added: declare the conflict, or give the retriever its own workspace and lock file.
  - Harder: development uses `uv sync --all-packages`; a plain `uv sync` installs only the root, which has no packages. `make setup`, CI and the README are updated to match.
  - Harder: path-based filters elsewhere must follow the layout. Pre-commit's mypy hook filtered on the old `docagent_core/` path and silently stopped checking the moved package until its pattern was updated. Workspace members are listed explicitly (not with a `services/*` glob), so placeholder folders without a `pyproject.toml` are not treated as members.
  - Revisit if the PyTorch conflict cannot be handled within one workspace, or if a service needs a dependency version the others cannot use.
