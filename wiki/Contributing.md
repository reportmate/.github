# Contributing

`CONTRIBUTING.md` and `CLA.md` in this repository set the terms for contributing
to **every** ReportMate repository. This page summarizes them; the files
themselves are authoritative.

- [CONTRIBUTING.md](https://github.com/reportmate/.github/blob/main/CONTRIBUTING.md)
- [CLA.md](https://github.com/reportmate/.github/blob/main/CLA.md)

## Licensing

ReportMate is split-licensed:

| Component | License |
|---|---|
| Server (API, web dashboard), the CLI and the MCP server | AGPL-3.0 |
| Endpoint agents, native apps, the website, Terraform modules, deployment tooling | MIT |

A separate commercial license is offered for organizations whose policies do not
permit AGPL. `CONTRIBUTING.md` states plainly that offering that commercial
option is part of how the project sustains itself, and that this is why
contributions are accepted under the CLA.

Always confirm a specific repository's license against its own `LICENSE` file.

## Contributor License Agreement

Opening a pull request against any ReportMate repository constitutes agreement to
the CLA for that contribution, and for future contributions unless you say
otherwise in writing at the time you submit. The terms in `CLA.md`:

| Clause | What it says |
|---|---|
| You keep your copyright | Nothing is assigned; the agreement grants licenses |
| Copyright license | A perpetual, worldwide, non-exclusive, royalty-free, irrevocable license to reproduce, modify, display, sublicense, and distribute your contribution |
| Relicensing | ReportMate may license and relicense your contribution under any terms, open source or commercial. This dual-licensing right is stated as the purpose of the agreement |
| Patent license | An equivalent patent grant, limited to claims necessarily infringed by your contribution; it terminates for any entity that brings patent litigation over a contribution |
| Your right to contribute | You confirm the work is yours and that you may grant these licenses, including obtaining employer permission where the employer holds rights |
| No obligation | You are not expected to support your contribution, which is provided as is |
| DCO | Sign-off is required in addition to the agreement |

`CLA.md` carries its own notice that it is a template provided for transparency,
not legal advice, and that it is pending review by counsel. Read it yourself
before contributing.

## Sign your commits

Every commit must be signed off under the
[Developer Certificate of Origin 1.1](https://developercertificate.org/):

```
git commit -s
```

That appends a `Signed-off-by` line with your name and email, certifying you have
the right to submit the work.

Nothing in this repository automates that check — see [[Shared-Workflows]] — so a
missing sign-off is caught in review, if at all. Add it yourself.

## Pull requests

The four expectations `CONTRIBUTING.md` sets:

1. Branch from the repository's default branch and open the pull request against
   it.
2. Keep each pull request to one change; do not mix unrelated work.
3. Match the style and conventions of the surrounding code.
4. Make sure the project builds and its checks pass before requesting review.

Each repository will have its own build, test, and lint commands. Read that
repository's `README.md` and wiki for how to run them.

## Where to ask

Use the issue tracker of the repository the question is about, not this one.
Issues here are for the org profile, the shared community health files and
cross-repository design tracking. There is no `SUPPORT.md` or `SECURITY.md`
published here. Report security issues privately with "Report a vulnerability" on
the affected repository's Security tab.
