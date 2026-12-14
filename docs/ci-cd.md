# CI/CD contract

The `Jenkinsfile` itself is a thin call into `jenkins-library`'s
`nodeContainerRelease` shared step (`@Library('jenkins-library') _`)
— stage logic lives there, not in this repo.

The shared step's first stage loads all non-secret config below from a
**Jenkins Config File Provider Properties file** (`sharedConfigFileId:
'ute-demo-nodejs-cicd-config'` in the `Jenkinsfile`, defined under the
`ute` Folder in Jenkins itself — Manage Jenkins has no
Environment Injector folder/job "Environment Variables" section usable
for Multibranch Pipeline items, so this is the mechanism instead) and
sets each key as an env var before any other stage runs. Every stage
downstream reads them the exact same way a folder-level env var would
have been read.

The Jenkins multibranch pipeline has two boundaries:

- every branch and pull request: exact dependency install, lint, HTTP tests,
  OCI build and a container healthcheck;
- an annotated semantic version tag (`vX.Y.Z`): a non-overwritable GHCR tag is
  published and its immutable digest recorded.

The `Jenkinsfile` passes `publishOnly: true`: no promotion or deployment stage
runs, and Jenkins never connects to a deployment target. A deployment, when one
is wanted, is a pull request to the `gitops` repository that names the digest.
The GHCR push credential is the `registryCredentialsId` parameter in the
`Jenkinsfile` (`ghcr-under-tree-e-publish`), a credential ID, never a value.

## Config File contents (`ute-demo-nodejs-cicd-config`, Properties type)

Set these **non-secret environment variables** as `KEY=value` lines:

| Variable | Value |
|---|---|
| `SECRET_SCAN_ENABLED` | `true` to run the containerized gitleaks secret-scan stage (blocking — fails the build on any real finding) |
| `SONARQUBE_ENABLED` | `true` — the SonarQube installation, credential, and webhook are configured (Quality Gate blocks the build) |
| `SONARQUBE_SERVER` | `SonarQube` — the Jenkins SonarQube installation name (`Manage Jenkins` → `System` → `SonarQube servers`) |
| `SUPPLY_CHAIN_SCAN_ENABLED` | `true` to run containerized Trivy (HIGH/CRITICAL fails the build) and Syft (CycloneDX SBOM artifact) — no agent binary install needed |
| `PERFORMANCE_TEST_ENABLED` | `true` to run a k6 load test (`tests/load/smoke.js`) against a release-tag build only — advisory, never fails the build; results are archived as `artifacts/k6-summary.json` |

The Config File holds no credential IDs: the only credential, the GHCR push
credential, is named in the `Jenkinsfile`. The credential itself (the Jenkins
Credentials store entry, username/password with GHCR package write for
`under-tree-e/ute-demo-nodejs`) is created separately in Jenkins Credentials.

SonarQube's credential is not named in this repository either: it lives on the
`SonarQube` installation itself (`Manage Jenkins` → `System` → `SonarQube
servers` → credential), not as a Config-File-referenced ID, because
`withSonarQubeEnv()` reads it from the installation, not an env var. That
SonarQube server must also have a webhook configured back to this Jenkins
controller (`<jenkins-url>/sonarqube-webhook/`) — without it,
`waitForQualityGate()` blocks for its full timeout on every build before
failing closed.

## Secret scanning

gitleaks runs twice, with the same baseline (`.gitleaks-baseline.json`):

- before each commit, through the `gitleaks` hook in `.pre-commit-config.yaml`
  (`pre-commit install` once per clone; `pre-commit run --all-files` checks the
  whole tree);
- in Jenkins, as the secret-scan stage when `SECRET_SCAN_ENABLED=true`.

## Local gates

Commands that work without a running instance of the app:

```bash
make lint          # prettier --check, via src/
```

Commands that need the app already running (start it first with
`make run` in a separate shell, or `npm run watch` in `src/`):

```bash
make test          # httpyac base-tests.http against TEST_BASE_URL (default http://127.0.0.1:3000)
make test-health    # httpyac health-tests.http against TEST_BASE_URL
```

`make image` and `make image-smoke` build a local OCI image and verify its
Docker healthcheck; both need Docker and do not need the app already
running. `tests/load/smoke.js` (k6) needs a running app and is advisory
only — it is not a merge gate.
