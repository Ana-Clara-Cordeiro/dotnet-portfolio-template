# dotnet-portfolio-template

Base template for my .NET portfolio projects.

## What's included

| File | Purpose |
| --- | --- |
| `global.json` | Pins the .NET SDK version (10.0.100, rolling forward to the latest feature band). |
| `Directory.Build.props` | Shared build settings for every project: `net10.0`, nullable reference types, implicit usings, recommended analyzers, code style enforced in the build, and warnings treated as errors. |
| `Directory.Packages.props` | Enables central package management, so NuGet versions are declared in one place. |
| `.editorconfig` | Formatting and code style rules, checked by the analyzers and by `dotnet format`. |
| `Template.slnx` | Empty solution file to add projects to. |
| `.github/workflows/ci.yml` | CI on pushes and pull requests to `main`: restore, format check, build and test. |
| `.github/ISSUE_TEMPLATE/` | Issue forms for feature requests and bug reports. Blank issues are disabled. |
| `.github/pull_request_template.md` | Pull request description with summary, related issue, test steps and a checklist. |
| `docs/README-template.md` | Starting point for the README of a new project. |
| `CHANGELOG.md` | Changelog in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. |
| `LICENSE` | MIT license. |

## How to use

1. On GitHub, click **Use this template** > **Create a new repository**.
2. In the new repository, replace `README.md` with the contents of `docs/README-template.md`, then fill it in.

## Conventions

### Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

| Type | Use for |
| --- | --- |
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `test:` | Adding or changing tests |
| `docs:` | Documentation only |
| `chore:` | Maintenance, configuration and tooling |
| `ci:` | CI workflow changes |

Example:

```text
feat: add endpoint to list orders by customer
```

### Branches

Branch names start with the type of change:

- `feat/...` for features, such as `feat/orders-endpoint`
- `fix/...` for bug fixes, such as `fix/null-customer-name`
- `docs/...` for documentation, such as `docs/setup-guide`

## License

This project is licensed under the [MIT License](LICENSE).
