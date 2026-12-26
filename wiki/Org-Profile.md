# Org Profile

`profile/README.md` is the page GitHub renders above the repository list at
[github.com/reportmate](https://github.com/reportmate). The path is fixed: the
file must be at `profile/README.md` in a repository named `.github`, or GitHub
will not pick it up. A `README.md` at the root of this repository is *not* the
profile — it describes this repository only.

## What it currently says

The profile is a single Markdown page with these sections, in order:

| Section | Content |
|---|---|
| Header | Name, tagline, a short summary, a demo button, and links to the website, the API docs and the OpenAPI spec |
| Hero image and screenshots | The dashboard screenshot, then three screenshots in a table: device list, device detail, installs |
| What it does | How collection works and seven bullets: cross-platform, ten modules, real-time dashboard, native apps, REST API, command line, multi-cloud |
| Architecture | The Collection → Transmission → Ingestion → Storage → Display pipeline as a Mermaid flowchart |
| The command line | `reportmateutil`, with sample commands |
| Quick start | Running the stack with Docker Compose, and where to go for production |
| Repositories | One table with Server, Agent, App, Tooling, Deploy and Project rows, each listing repo, stack, license, and a one-line description |
| Project documentation | Links to the repository wiki index and the shared application layer proposal |
| Releases and signing | What public repositories build, and where signing happens |
| Part of a bigger toolkit | BootstrapMate, Munki and Cimian |
| Open core | The license split and the self-host / managed choice |
| Contributing | Links to `CONTRIBUTING.md` and `CLA.md` in this repository |

The header block is wrapped in `<div align="left">` and the hero image in
`<div align="center">`, since GitHub Markdown has no other way to control
alignment.

## Images

The hero image is referenced by absolute raw URL from the `reportmate-website`
repository, not from a file in this repo. That is deliberate: it keeps one copy
of the screenshot, in the repo that already publishes it. It also means the
profile breaks if that file is renamed or the website repo becomes private.

`profile/` holds four PNGs. The profile shows `reportmate_devices.png`,
`reportmate_device.png` and `reportmate_installs.png`;
`reportmate_dashboard.png` is unused.

## Editing it

1. Edit `profile/README.md` and open a pull request as you would anywhere else.
2. The change is live on the org page as soon as it merges to the default
   branch; there is no build step.
3. Keep the repository table in step with reality — repo name, stack, and
   license — since this page is where most people first learn what each repo is
   for. Verify a license claim against the `LICENSE` file in the repo itself
   rather than against the table.
