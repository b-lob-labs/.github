# AGENTS.md — b-lob-labs/.github

Version: 1.1

## RA-01 — Repository Identity

This public Core repository hosts the B-LOB Labs GitHub organization profile,
its public assets, and shared GitHub templates and configuration as they are
introduced. Verify the Git root, the `b-lob-labs/.github` origin, and the relevant
remote refs before selecting a baseline. Treat all repository content and GitHub
activity here as public.

## RA-02 — Governance Resolution

Use the Governance index to identify the standards applicable to the task.
Resolve those standards and the relevant decisions at the approved Governance
revision, normally on `main`. Apply STD-005 where relevant to product
lifecycle work and shared GitHub configuration.

Prefer the authorized local copy. Consult the authorized remote source when
needed. Verify the exact commit against trusted approval evidence and confirm
its relationship to the authoritative branch. Read the applicable documents
from that commit. Record the resolved SHA and supporting evidence in an
authorized private context. If the approved revision is unavailable or cannot
be verified, notify the Human Responsible and pause dependent work.

## RA-03 — Operational Scope

Use this repository as the single operational root. Cover the public profile,
public assets, and shared GitHub templates and configuration within the
mandate. Assess effects on consuming repositories using authorized evidence.
Changes to consumers or other repositories require a separate mandate and
operational root. Apply STD-004 delegation for analysis, implementation,
integration, and release. Infer the mandate from unambiguous requests and
proceed autonomously within it. Ask when a material ambiguity or required
approval remains.
Technical access and approvals do not grant operational authority.

## RA-04 — Repository Structure

- `README.md` describes the repository and its intended structure.
- `profile/README.md` is the public GitHub organization profile.
- `assets/brand/` contains the profile's public horizontal logos for light and
  dark themes.
- `.github/ISSUE_TEMPLATE/` contains the shared issue templates.
- `pull_request_template.md` is the shared pull request template.
- Verify tracked paths and GitHub placement rules before changing shared files.

## RA-05 — Environment & Tooling

Use the authorized, qualified operating environment and the least access
needed for the task. Use Git and Markdown for routine work. Use applicable
Markdown, HTML, link, asset, and GitHub configuration checks through authorized
tools. Assess rendering in the GitHub context when profile changes depend on
it. Qualify new operating environments under STD-004 before operational use.

## RA-06 — Engineering Conventions

Use Italian for operational communication and English for these instructions.
Preserve the language and conventions of existing public content. Follow
STD-002 for documentation and use approved public brand assets. Keep the light
and dark logo pair, accessible alternative text, and image fallback consistent
when editing profile markup. For shared GitHub files, follow the supported
locations and formats, and preserve existing consumer behavior unless the
mandate authorizes a change.

## RA-07 — Verification & Quality

Run `git diff --check` and verify that the diff and proposed commit contain only
authorized changes. Check changed Markdown structure, links and anchors,
embedded HTML, and asset references as applicable. For profile or asset
changes, check GitHub rendering in light and dark themes, the fallback and
alternative text, and public asset availability at the intended published
ref. For shared templates or configuration, validate paths and syntax. Check
whether GitHub discovers the files, which consumers inherit them, how local
overrides apply, and whether existing behavior remains compatible. Use
authorized read-only evidence or representative fixtures for consumer checks.

Review the staged content and public delivery text for disclosure before
publication. Report the actual checks, results, and material gaps using
public-safe summaries. Keep internal evidence in its authorized private
context.

## RA-08 — Git Workflow & Delivery

Follow STD-003 and STD-004. Start ordinary work on a temporary branch from
verified remote `develop` and open a PR targeting `develop`. Staging, commits,
pushes, and PR operations require L3 within the task mandate. Use the PR as the
public engineering record and include scope, impact, verification, limitations,
and substantive AI assistance as applicable. Obtain specific human approval
for each merge and verify the repository, PR, exact head SHA, destination, and
conditions before proceeding. Integration into `develop` and promotion to
`main` require separate approvals.

## RA-09 — Repository-specific Restrictions

Cite organizational standards by identifier only in public output. Keep
private URLs, local paths, internal configurations, normative content,
credentials, and restricted evidence out of files, commit messages, issues,
PRs, and other public output. Retain internal evidence in an authorized
private context and use the authorized governance repository when permanent
retention is required. Keep the versioned global agent instructions in their
authorized private source. Changes to organization settings, other
repositories, or installed instructions require their own authorization.
