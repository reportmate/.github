# .github

This is the ReportMate organization's `.github` repository. GitHub treats a
repository with this name specially: it holds the organization's public profile
page and supplies default community health files to every other repository in the
org that does not define its own.

Nothing here is application code. If you are looking for how ReportMate works,
start at one of the repos in the table below.

## What this repo currently contains

| Path | What it is |
|---|---|
| `profile/README.md` | The org profile shown at github.com/reportmate |
| `CONTRIBUTING.md` | Org-wide contribution guide, inherited by every repo |
| `CLA.md` | The Contributor License Agreement referenced by the guide |
| `profile/reportmate_*.png` | Product screenshots |
| `profile/live_demo_button.svg` | The demo button on the profile |
| `branding/` | Shared logos, mark, social card and app icon source; link these files instead of copying them |
| `architecture/shared-application-layer.md` | Proposal for a shared application layer across repositories, tracked in [issue #11](https://github.com/reportmate/.github/issues/11) |
| `wiki/README.md` | Index of component docs |
| `.gitignore` | Ignore rules |

There are **no issue templates, no pull request template, and no shared
workflows** — see [[Issue-and-PR-Templates]] and [[Shared-Workflows]] for what
that means in practice and what could live there.

## Pages in this wiki

| Page | What it covers |
|---|---|
| [[Org-Profile]] | What `profile/README.md` renders and how to change it |
| [[Issue-and-PR-Templates]] | What GitHub would inherit from here, and what is present today |
| [[Shared-Workflows]] | Reusable workflows: not currently present, and what could go here |
| [[Contributing]] | Licensing, the CLA, DCO sign-off, and pull request expectations |

## ReportMate repos

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-app-swift](https://github.com/reportmate/reportmate-app-swift) | ReportMate for Mac (SwiftUI) |
| [reportmate-app-csharp](https://github.com/reportmate/reportmate-app-csharp) | ReportMate for Windows (WPF) |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |
