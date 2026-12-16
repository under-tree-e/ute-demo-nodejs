# ute-demo-nodejs

UTE Specification v1.1: https://app.notion.com/p/42b835bcec6d8181ab68e72f3c344479

Node.js Express demo web app (EJS views, optional MongoDB todo app, Redis
sessions, Microsoft Entra ID login, App Insights and Prometheus metrics). It is
the reference service for the Jenkins pipeline: it builds, tests and publishes
its image to GHCR and deploys nothing; deployment comes through a gitops pull
request.

## Stack and layout

- Node.js 20 (`engines: >=20`), ES modules; application code in `src/`
  (`server.mjs`, `routes/`, `views/`, `todo/`, `public/`).
- HTTP integration tests are httpYac `.http` files in `src/tests/`; the k6 load
  test is `tests/load/smoke.js`.
- Container: `Dockerfile` (base pinned by digest, kept current by Renovate,
  `renovate.json`); local-only stack `docker-compose.yml` on `127.0.0.1`.
- Configuration is read from environment variables; `.env.example` lists them.

## Commands

- `make install` — `npm ci` in `src/`.
- `make lint` — Prettier check (`npm run lint` in `src/`).
- `make run` — start the app with nodemon on port 3000 (`PORT` overrides).
- `make test` / `make test-health` — httpYac tests against a running app
  (`TEST_BASE_URL`, default `http://127.0.0.1:3000`).
- `make image` / `make image-smoke` — build the OCI image and wait for its
  Docker healthcheck.

## Gates

- GitHub Actions `CI` (`.github/workflows/ci.yml`) calls
  `ute-workspace/ci-templates` `node-ci.yml@v1` with Node 20 in `src/`.
- Jenkins (`Jenkinsfile`) calls `jenkins-library` `nodeContainerRelease`
  with `publishOnly: true`: install, lint, HTTP tests, image build and
  healthcheck on every branch and pull request, GHCR publication on a release
  tag; gitleaks, SonarQube and Trivy/Syft by default (step parameters, no
  Config File). See `docs/ci-cd.md`.
- pre-commit (`.pre-commit-config.yaml`) runs gitleaks with
  `.gitleaks-baseline.json` before each commit.

## Project rules

- Stage logic belongs in `jenkins-library`; keep the `Jenkinsfile` a thin call.
- Releases are annotated `vX.Y.Z` tags that publish an immutable GHCR image.
  No deployment manifests, triggers or runtime secrets live here; Jenkins
  never connects to a deployment target.
- The `Jenkinsfile` names credential IDs only, never secret values.
- `SESSION_SECRET` is required when `NODE_ENV=production`.
- Known gitleaks findings are recorded in `.gitleaks-baseline.json`.
- `CHANGELOG.md` is for releases only.
- `.claude/settings.json` denies reading or editing env files, secrets and keys
  and destructive commands; keep it.
