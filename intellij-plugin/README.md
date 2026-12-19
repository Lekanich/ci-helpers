# IntelliJ Platform plugins

Shared CI for the IntelliJ Platform plugins.

GitHub reads reusable workflows only from `.github/workflows/` (no subfolders).
For this reason, the workflow files are in `.github/workflows/`. Their names start with `intellij-plugin-`.
This folder keeps the documentation and the caller templates.

## Workflows

| Workflow | Purpose |
|---|---|
| `.github/workflows/intellij-plugin-build.yml` | `./gradlew check` and `./gradlew verifyPlugin` in two parallel jobs |
| `.github/workflows/cleanup-workflow-runs.yml` | Deletes old workflow runs. It is general and not specific to plugins |

## Use in a plugin repository

1. Copy `examples/build.yml` to `.github/workflows/build.yml`.
2. Copy `examples/cleanup.yml` to `.github/workflows/cleanup.yml`.
3. Add `with:` inputs only for values that are different from the defaults.

The caller keeps these parts:

- The triggers (`on:`), including `paths:` filters.
- `concurrency:`.
- Jobs that only one plugin has, for example a README badge job or Docker tests.

## Inputs of `intellij-plugin-build.yml`

| Input | Default | Description |
|---|---|---|
| `java-version` | `21` | Java version for Gradle |
| `java-distribution` | `zulu` | Distribution for `actions/setup-java` |
| `test` | `true` | Run the Test job |
| `check-command` | `check --console=plain` | Gradle arguments of the Test job |
| `test-timeout-minutes` | `30` | Timeout of the Test job |
| `verify` | `true` | Run the Verify job |
| `verify-command` | `verifyPlugin` | Gradle arguments of the Verify job |
| `verify-timeout-minutes` | `30` | Timeout of the Verify job |
| `free-disk-space` | `true` | Delete .NET and Haskell (about 10 GB) before the Verify job |
| `coverage-report` | empty | Coverage XML path. When set: upload to Codecov, and on push the artifact `kover-report` |
| `upload-test-results` | `false` | On push, upload JUnit XML as the artifact `test-results` |

Secret: `codecov-token`. It is necessary only when `coverage-report` is set.

Artifacts that the workflow uploads are available to the other jobs of the caller run.
Example: a badge job in the caller can download `kover-report` and `test-results`.

## Environment in the Gradle steps

- `CI=true`
- `GITHUB_ACTOR`, `GITHUB_TOKEN`, and `GH_TOKEN` (the token of the run, read access)

## Versions

The callers use an exact tag, for example `@v1.0.0`. They do not use a moving tag.
A change of the shared workflows does not reach a plugin until the plugin changes its tag.

- A change that is compatible with the callers: tag `v1.x.y`. Then update the callers to the new tag.
- A change that is not compatible (an input is removed or renamed, or a default changes the behavior): tag `v2.0.0`.
  Then update the callers.

```bash
git tag v1.0.0
git push origin v1.0.0
```
