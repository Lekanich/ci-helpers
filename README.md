# ci-helpers

Shared GitHub Actions workflows for my repositories.

| Folder | Content |
|---|---|
| `intellij-plugin/` | CI for IntelliJ Platform plugins: [documentation and caller templates](intellij-plugin/README.md) |
| `.github/workflows/` | All reusable workflows. GitHub reads them only from this folder |

Workflows that are specific to one kind of project start with the name of their folder, for example `intellij-plugin-build.yml`.
General workflows have no prefix, for example `cleanup-workflow-runs.yml`.
