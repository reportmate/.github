# Issue and PR Templates

## Current state

**There are no issue templates and no pull request template in this repository.**

Opening an issue in any ReportMate repository therefore gives you a blank text
box, and opening a pull request gives you an empty description. Neither is a
misconfiguration to work around — nothing is inherited because nothing has been
defined. Say what you would have put in a template: what you did, what you
expected, what happened, and the versions involved.

Individual repositories may still define their own templates. Check the repo you
are filing against before assuming there is no form to fill in.

## How inheritance would work

If templates were added here, GitHub would offer them in every repository in the
org that does not define its own. Repository-level files always win; the
org-level ones are a fallback, never a merge.

The paths GitHub looks for in an org `.github` repository:

| Path | Effect |
|---|---|
| `.github/ISSUE_TEMPLATE/*.yml` or `*.md` | Issue forms and templates offered when opening an issue |
| `.github/ISSUE_TEMPLATE/config.yml` | Whether blank issues are allowed, plus contact links |
| `.github/PULL_REQUEST_TEMPLATE.md` | Prefills the pull request description |
| `CODE_OF_CONDUCT.md` | Linked from the community profile |
| `SECURITY.md` | Backs the "Report a vulnerability" flow |
| `SUPPORT.md` | Linked when someone opens an issue |
| `FUNDING.yml` | Adds the Sponsor button |

Note the asymmetry: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`,
`SUPPORT.md` and `FUNDING.yml` are found at the repository root, while issue and
pull request templates must sit under a `.github/` directory *inside* this
repository.

## What is inherited today

Only `CONTRIBUTING.md`. It sits at the root of this repository, so GitHub links
it from the issue and pull request flows of every ReportMate repo that has no
`CONTRIBUTING.md` of its own. `CLA.md` is not a file GitHub knows about; it is
reachable because `CONTRIBUTING.md` links to it.

There is no `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, or `FUNDING.yml`
in this repository. Report security issues privately with "Report a
vulnerability" on the affected repository's Security tab.

## Adding templates

Adding any of the above is a normal pull request against this repository. It
takes effect across the org as soon as it merges — there is no build or sync
step. Because one file changes the experience of every repo at once, keep it
generic: a template that assumes a Python codebase will be wrong for the Swift
and C# agents and the Terraform modules.
