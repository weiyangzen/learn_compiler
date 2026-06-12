# Research: sources/rustup/ci/actions-templates/test-docs-template.yaml

## Purpose

This template builds and optionally deploys rustup user and developer documentation with mdBook.

## Important APIs and Data Structures

Important structures are the `doc` job, full checkout, `taiki-e/install-action` installing `mdbook@0.5.2`, stable and main branch checkouts, user-guide and dev-guide build steps, temporary book layout, and forced push to `gh-pages` using `GITHUB_TOKEN`.

## Control Flow

The job builds stable docs except on PR/merge-group events, always builds main user-guide under `/devel` and dev-guide under `/dev-guide`, then deploys on non-PR, non-release branch events.

## Dependencies

It depends on GitHub Actions, mdBook, git branch availability, repository doc directory structure, and GitHub token permissions.

## Integration Points

The template integrates with rustup documentation publishing and generated CI.

## Risks

Risks include branch checkout side effects, doc directory transition handling becoming stale, forced `gh-pages` updates overwriting unexpected content, and mdBook version drift.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
