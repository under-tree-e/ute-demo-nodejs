# CI/CD contract

The `Jenkinsfile` itself is a thin call into `jenkins-library`'s
`nodeContainerRelease` shared step (`@Library('jenkins-library') _`)
— stage logic lives there, not in this repo.

The step needs no Jenkins Config File: its scan switches are step parameters
with safe defaults (jenkins-library `v1.4.0` and later), and this `Jenkinsfile`
keeps the defaults.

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

## Scans and SonarQube

| Parameter | Default | What runs |
|---|---|---|
| `secretScan` | `true` | Containerized gitleaks secret scan; a real finding fails the build |
| `supplyChainScan` | `true` | Containerized Trivy (HIGH/CRITICAL) and Syft (CycloneDX SBOM artifact); blocking on a release tag |
| `performanceTest` | `false` | k6 load test (`tests/load/smoke.js`) on a release-tag build only; results archived as `artifacts/k6-summary.json` |

Only `true` or `false` is accepted. To change a switch, pass it to
`nodeContainerRelease` in the `Jenkinsfile`; environment variables such as
`SECRET_SCAN_ENABLED` no longer change the build.

The SonarQube analysis always runs, on the Jenkins SonarQube installation
named `SonarQube` unless the `SONARQUBE_SERVER` environment variable names
another one; a failed Quality Gate, or an analysis that could not run, fails
the build. The library polls the analysis result itself, so no SonarQube
webhook back to Jenkins is needed. Its credential lives on that installation (`Manage Jenkins` →
`System` → `SonarQube servers`), not in this repository. The only credential
this repository names is the GHCR push credential in the `Jenkinsfile`; the
credential itself (username/password with GHCR package write for
`under-tree-e/ute-demo-nodejs`) is created separately in Jenkins Credentials.

## Secret scanning

gitleaks runs twice, with the same baseline (`.gitleaks-baseline.json`):

- before each commit, through the `gitleaks` hook in `.pre-commit-config.yaml`
  (`pre-commit install` once per clone; `pre-commit run --all-files` checks the
  whole tree);
- in Jenkins, as the secret-scan stage (`secretScan: true`, the default).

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
