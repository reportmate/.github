# Shared Workflows

## Current state

**There are no workflows in this repository — not currently present.**

This repository has no `.github/workflows/` directory, so it defines no reusable
workflows and no composite actions, and it runs no CI of its own. Every
ReportMate repository owns its complete CI and release configuration. If you are
tracing a build, look in that repository's own `.github/workflows/`, not here
(the Azure Terraform module keeps its pipelines in `pipelines/`).

An important distinction: unlike `CONTRIBUTING.md` and issue templates, workflows
in an org `.github` repository are **never inherited automatically**. Nothing runs
in another repo because it exists here. A reusable workflow only executes when a
calling repository explicitly references it with `uses:`.

## What could live here

The following is a description of the mechanism, not of anything that exists in
the repository today.

A workflow in this repo's `.github/workflows/` that declares the
`workflow_call` trigger can be called from any repository in the org:

```
jobs:
  build:
    uses: reportmate/.github/.github/workflows/example.yml@main
```

The doubled `.github/.github/` is correct — the first segment is the repository
name and the second is the directory inside it.

Candidates that would suit an org this shape, given that its repositories span
Python, TypeScript, Swift, C#, Rust, HCL, and Docker:

| Candidate | Why it would fit |
|---|---|
| A CLA or DCO check | `CONTRIBUTING.md` requires a `Signed-off-by` line on every commit, and nothing currently enforces it |
| A stale-issue or stale-PR sweeper | Uniform triage across twelve repositories |
| A dependency-review or vulnerability-scan job | One policy rather than twelve |
| A release-notes or changelog job | Consistent release formatting across repos with very different toolchains |
| A shared linter for Markdown or YAML | The parts of the codebase that look alike everywhere |

Language-specific build and test workflows are a poor fit for this repository:
they would be shared by name only, and each repo's toolchain differs enough that
the shared workflow would be mostly parameters.

## If you add one

- A reusable workflow must be triggered by `workflow_call`, and it does nothing
  until a repository is updated to call it.
- Secrets are not inherited across the call. They must be passed explicitly, or
  declared as organization secrets and made visible to the calling repository.
- Changing a workflow here changes every repository that calls it, at once.
  Reference it from a tag rather than `@main` if you want callers to pick up
  changes deliberately.
