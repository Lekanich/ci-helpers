# IntelliJ Platform plugins

Shared CI for the IntelliJ Platform plugins.

GitHub reads reusable workflows only from `.github/workflows/` (no subfolders).
For this reason, the workflow files are in `.github/workflows/`. Their names start with `intellij-plugin-`.
This folder keeps the documentation and the caller templates.

## Workflows

| Workflow | Purpose |
|---|---|
| `.github/workflows/intellij-plugin-test.yml` | `./gradlew check`. It can upload the coverage report |
| `.github/workflows/intellij-plugin-verify.yml` | `./gradlew verifyPlugin` |
| `.github/workflows/intellij-plugin-update-badges.yml` | Updates the coverage badges, the coverage table in the README, and the coverage history file |
| `.github/workflows/cleanup-workflow-runs.yml` | Deletes old workflow runs. It is general and not specific to plugins |

## Use in a plugin repository

1. Copy `examples/build.yml` to `.github/workflows/build.yml`.
2. Copy `examples/cleanup.yml` to `.github/workflows/cleanup.yml`.
3. Add `with:` inputs only for values that are different from the defaults.

For coverage badges, copy `examples/build-with-badges.yml` instead of `examples/build.yml`. Read "Coverage badges and history".

The caller keeps these parts:

- The triggers (`on:`), including `paths:` filters.
- `concurrency:`.
- Jobs that only one plugin has, for example a README badge job or Docker tests.

## Inputs of `intellij-plugin-test.yml`

| Input | Default | Description |
|---|---|---|
| `java-version` | `21` | Java version for Gradle |
| `java-distribution` | `zulu` | Distribution for `actions/setup-java` |
| `command` | `check --console=plain` | Gradle arguments |
| `timeout-minutes` | `30` | Timeout of the job |
| `coverage-report` | empty | Coverage XML path. When set: upload to Codecov, and on push the artifact `kover-report` |
| `upload-test-results` | `false` | On push, upload JUnit XML as the artifact `test-results` |
| `codecov` | `true` | Upload the coverage report to Codecov. Used only when `coverage-report` is set |

Secret: `codecov-token`. It is necessary only when `coverage-report` is set.

## Inputs of `intellij-plugin-verify.yml`

| Input | Default | Description |
|---|---|---|
| `java-version` | `21` | Java version for Gradle |
| `java-distribution` | `zulu` | Distribution for `actions/setup-java` |
| `command` | `verifyPlugin` | Gradle arguments |
| `timeout-minutes` | `30` | Timeout of the job |
| `free-disk-space` | `true` | Delete .NET, Haskell, Android, and Docker images (about 30 GB) before the job |

Artifacts that the workflow uploads are available to the other jobs of the caller run.
Example: a badge job in the caller can download `kover-report` and `test-results`.

## Coverage badges and history

The workflow `intellij-plugin-update-badges.yml` keeps three things current after each push to the main branch:

- Two badges in the README (`lines` and `instructions`). The workflow adds them when they are missing.
  It puts them after the first heading, or at the top. Keep them outside the `<!-- Plugin description -->` block.
- The table `## coverage` in the README, with one new row for each new result.
- The history file, with every row. The default is `docs/coverage-history.md`.

The workflow does not add a row when the instruction counters and the test count are the same as in the newest row.

Use it like this:

1. In the plugin, make `./gradlew check` write an XML coverage report. Use Kover or JaCoCo. The workflow reads both formats.
   - Kotlin plugin: apply Kover, and set `kover { reports { total { xml { onCheck = true } } } }`.
     The report is `build/reports/kover/report.xml`. Kover works only with the Kotlin Gradle plugin.
     A plugin with Java sources only gets an empty report.
   - Java plugin: apply JaCoCo. Set `xml.required = true` on `jacocoTestReport`, and make `check` depend on it.
     The report is `build/reports/jacoco/test/jacocoTestReport.xml`. The IntelliJ Platform needs three more settings,
     or the report shows wrong coverage:
     - On the `test` task, set `isIncludeNoLocationClasses = true` in `JacocoTaskExtension`.
       The IDE class loader loads the classes without a code source location, and JaCoCo skips them by default.
     - On the `test` task, set `excludes = listOf("jdk.internal.*")` in `JacocoTaskExtension`.
     - On `jacocoTestReport`, set `classDirectories` to `build/instrumented/instrumentCode`.
       The tests load the instrumented classes, and JaCoCo matches classes by their bytes.
2. In the caller, call the test workflow in a job `test`. Call the verify workflow in a job `verify`.
   The badge job then does not wait for Verify.
   The `test` job sets `coverage-report` and `upload-test-results: true`. Set `codecov: false` when the plugin has no Codecov token.
3. Add the job `update-badges`. It needs `test`, runs on pushes only, and gives `permissions: contents: write`.
   See `examples/build-with-badges.yml`.

The workflow commits to the branch of the run with `GITHUB_TOKEN`. A branch protection rule that blocks this push stops the job.

| Input | Default | Description |
|---|---|---|
| `readme` | `README.md` | README with the badges and the table |
| `history-file` | `docs/coverage-history.md` | File with the full history. The workflow creates it when it is missing |

## Release and Git scripts

The folder `intellij-plugin/scripts/` holds the scripts that run on the local machine.
Releases are local. No workflow publishes a plugin.

| Script | Use |
|---|---|
| `release.sh` | Patch the changelog, commit, tag, push, and run `./gradlew publishPlugin`. |
| `git-dashboard.sh` | Run the `gitDashboard` Gradle task with `git-statistic.init.gradle`. |
| `git-status-report.sh` | Run the `gitStatusReport` Gradle task with `git-statistic.init.gradle`. |

Each script works on the Git repository of the current folder.

Each plugin keeps the small stub `.github/scripts/release.sh`.
The stub downloads `release.sh` from the pinned tag, so a change is made one time here.
The stub is `templates/release-stub.sh`. Change `CI_HELPERS_TAG` in the stub to update a plugin.
Set `CI_HELPERS_URL` to test another script, for example a `file://` path.

The release script needs these conditions:

- The branch is `main`, and the worktree is clean.
- The Gradle property `pluginVersion` is set.
- The tag `v<pluginVersion>` does not exist locally or on `origin`.
- The Marketplace token is in the environment variable `INTELLIJ_TOKEN`, or in the file `token.txt`.

The `patchChangelog` step is optional. If it changes nothing, the tag goes on the current commit.

## Shared files

The folder `intellij-plugin/templates/` holds files that must be the same in all plugins:

- `.editorconfig`
- `.gitignore`
- `release-stub.sh` (copy it to `.github/scripts/release.sh`)

Copy a changed template into each plugin. Use this command to find the differences:

```bash
for d in Eye-Health HeadsOrTails MavenPluginSupport RaceInTheEditor advisor; do
  diff -q ci-helpers/intellij-plugin/templates/.gitignore $d/.gitignore
  diff -q ci-helpers/intellij-plugin/templates/.editorconfig $d/.editorconfig
done
```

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
