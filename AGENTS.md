# AGENTS.md

Guidance for coding agents working in this repository.

## Project overview

potto is a geospatial server that implements OGC API standards. It supports Python 3.13 and later and is managed
with `uv`; `.python-version` sets the interpreter used for development, CI and the docker image. It is built on
starlette/FastAPI, with a cyclopts CLI (`potto`), a starlette-admin UI, PostgreSQL/PostGIS persistence
(SQLModel/SQLAlchemy + Alembic) and an event-driven backend (FastStream over MQTT, with Mosquitto internally and
amqtt as the public broker).

The architecture is documented in the ADRs under `docs/decisions/`. Read the relevant ADR before changing an
extension point or a cross-cutting concern. The most important ones:

- `0002`: every extension point is a `typing.Protocol`. Implementations are plain classes that match by shape and
  do not subclass the protocol. Factories are `Callable` type aliases.
- `0003`: the core (`managers/`, `operations/`, `providers/`, `schemas/`, `authz/`) is HTTP-agnostic. It never
  takes or returns `Request`/`Response` objects, its exceptions carry no HTTP status codes, and callers identify
  themselves with `PottoUser | None`. Link generation, HTML rendering, content negotiation and the OpenAPI
  document live in `webapp/`.
- `0004`: every top-level resource has an owner, is private by default, and can be shared. See
  `docs/resource-ownership.md`.
- `0007` to `0011`: one pluggable manager protocol per resource type (server metadata, collections, processes,
  jobs, user accounts). `PostgisManager` implements several of them; `configurationfile` is a read-only
  alternative.
- `0012` to `0015`: collection item data comes from per-collection providers looked up in a registry
  (`providers/_registry.py`). Built-in feature providers: PostGIS, DuckDB, pyogrio, pygeoapi, collection config.
- `0016` to `0018`: long-running work is driven by events handled in workers (`eventhandlers/`); public
  notifications go through `pubsub/`.

New architectural decisions are recorded as ADRs using `docs/decisions/adr-template-minimal.md`, and added to the
`nav` in `zensical.toml`.

## Repository layout

- `src/potto/cliapp/`: CLI entry point (`potto_app`) and commands. Managers can register their own CLI groups.
- `src/potto/webapp/`: HTTP layer. `api/` is the JSON API (FastAPI routers), `routes/` the HTML web UI,
  `admin/` the admin UI, `templates/` and `static/` the frontend assets.
- `src/potto/managers/`: manager protocols (top-level modules) and implementations (`postgis/`,
  `configurationfile/`). `postgis/db/` holds models, queries, commands and Alembic migrations.
- `src/potto/providers/`: item data provider protocols, registries and implementations.
- `src/potto/schemas/`: pydantic models. `schemas/web/` and `schemas/cli/` hold presentation-specific schemas.
- `src/potto/authn/`, `src/potto/authz/`: pluggable authentication (local, OIDC) and authorization (local, OPA).
- `src/potto/eventhandlers/`, `src/potto/pubsub/`: internal event handling and the public pub/sub interface.
- `src/potto/config.py`: `PottoSettings` (pydantic-settings, `POTTO_` env vars, also read from `/run/secrets`).
- `tests/`: pytest suite. `tests/data/` holds test datasets.
- `docker/`: `Dockerfile`, `compose.dev.yaml` (development), `compose.ci.yaml` (CI).
- `docs/`: zensical documentation site, published to GitHub Pages.
- `spectral/`: OpenAPI lint rulesets.

## Development environment

The development environment is the docker compose stack described in `docs/development.md`. Do not use
`potto-dev.env`, and do not run the server, the tests or the `potto` CLI directly on the host. Never run a bare
`python`/`python3`; use `uv run`.

Every compose command needs `--env-file docker/local.env -f docker/compose.dev.yaml` and the `PYTHON_VERSION`
environment variable, which holds the contents of `.python-version`. Commands that build an image also need
`CURRENT_GIT_BRANCH` and `CURRENT_GIT_COMMIT`:

```shell
export CURRENT_GIT_BRANCH=$(git branch --show-current | tr '/' '-')
export CURRENT_GIT_COMMIT=$(git rev-parse --short HEAD)
export PYTHON_VERSION=$(cat .python-version)
DC="docker compose --env-file docker/local.env -f docker/compose.dev.yaml"
```

- Start the stack: `$DC up --watch --build`. The server is at <http://localhost:3001>. `src/potto` and `tests/`
  are synced live; changes to `pyproject.toml` or `uv.lock` trigger a rebuild; changes to `docker/Dockerfile`
  require `$DC build potto`.
- potto CLI: `$DC exec potto uv run potto <command>`.
- Unit and integration tests: `$DC --profile test run --rm potto-test`. Narrow the run by appending a command,
  for example `$DC --profile test run --rm potto-test uv run pytest tests/test_pubsub.py -k <expr>`.
- End-to-end (Playwright) tests: `$DC --profile e2e run --rm potto-e2e`.
- OGC CITE and API compliance checks: see `docs/api-compliance-testing.md`.

Be careful with `docker compose ... down -v`: `--profile` does not limit which volumes are removed, so it deletes
every named volume declared in the compose file, including the developer's `db` and `test-db` data. Remove a
specific volume with `docker volume rm <name>` instead.

## Static analysis

These run on the host and in CI, and must pass before a change is considered done:

```shell
uv run ruff format --check
uv run ruff check
uv run ty check
```

pre-commit runs the same tools, plus trailing-whitespace and end-of-file fixers.

## Database migrations

Schema changes to the PostGIS manager models (`src/potto/managers/postgis/db/models.py`) need an Alembic
migration, generated through the manager's CLI group inside the container:

```shell
$DC exec potto uv run potto postgis-manager check-for-changes
$DC exec potto uv run potto postgis-manager generate-migration "<message>"
$DC exec potto uv run potto postgis-manager upgrade
```

Review generated migrations before keeping them. Migration files are excluded from `ty`.

## Tests

- Tests use pytest with `--strict-markers`. Integration tests are marked `integration`; browser tests are marked
  `e2e`.
- Manager implementations are checked against a shared contract (`tests/manager_contract.py`,
  `tests/test_manager_contract.py`). Extend the contract when a manager protocol changes.
- Add or update tests together with code changes.

## Conventions

- Do not add dependencies (to any dependency group) without explicit approval from the maintainer. Propose the
  dependency and wait.
- When a problem appears to be caused by a dependency or lies outside the scope of the task, investigate it,
  report the evidence and the options, and wait for a decision before applying a workaround.
- Do not add decorative section-separator comments such as `# ── Section ───`.
- Keep HTTP concerns out of the core (see ADR `0003`), and model extension points as protocols (see ADR `0002`).
- Commit or push only when asked. The default branch is `main`; work on a feature branch.

## Writing docstrings

Re-read every docstring you write or change before finishing the task.

- Describe only the thing being documented: what it is for, what it does,
  what it returns, what it guarantees, and how it fails.
- Leave out the surrounding context: who calls it, why the callers need it,
  what other components do with its results or errors, and the history of
  the change. Write for a reader who has no knowledge of the current work
  session.
- Use technical, formal language. Avoid informal phrasing, and avoid
  wording that personifies the code or the client (for example, write "not
  part of the request" rather than "not asked", and "responds with 400" or
  "the response status is 400" rather than "answers 400").
- Give enough detail to be useful, in full, plain sentences. Brief does not
  mean clipped: avoid terse noun-phrase summaries that the reader must
  decode. Do not let the second sentence repeat the first. Avoid filler.
- A class that holds data (a dataclass, a record, a typed dict) describes
  only what it is and what each attribute means: units, conventions, and the
  meaning of special values such as None. It does not state guarantees that
  the class itself does not enforce, such as "expressed in this CRS", "a
  positive integer", "in UTC", or the default used when a value is missing.
  Those guarantees belong in the docstring of the function that creates the
  instances, because that function is what enforces them.
- State a guarantee only where it is enforced.

## Writing prose (docstrings and documentation)

- Do not restate what is obvious from the context, such as that a method
  acts on its own parameters. Write "The `arender_map()` method renders a map
  image", not "The `arender_map()` method renders the map that its
  parameters describe".
- Prefer a natural, direct construction over a nested relative clause. When
  the input must be mentioned, write "uses its input parameters to render a
  map image", not "renders the map that its parameters describe". Likewise,
  prefer "the data used to render the image" over "the data that the image
  was rendered from".
- Do not start list items with an article ("the", "a", "an"). Write list
  items that are fragments as noun phrases: "Collection name", not "the
  name of the collection".
