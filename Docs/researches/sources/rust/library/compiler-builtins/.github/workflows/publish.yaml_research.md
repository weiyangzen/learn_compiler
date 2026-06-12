# Research: sources/rust/library/compiler-builtins/.github/workflows/publish.yaml

## Purpose

This workflow automates release preparation for `compiler-builtins` using `release-plz`. It runs only on pushes to `main` and is scoped to the `publish` environment.

## Important APIs/Data Structures

The workflow defines one job, `release-plz`, with `pull-requests: write` and `contents: write` permissions. It checks out full history with `fetch-depth: 0`, installs nightly Rust, and invokes `release-plz/action` with `GITHUB_TOKEN`.

## Control Flow

On a `main` push, the job checks out the repository, updates and selects nightly Rust through rustup, then hands control to the pinned `release-plz` action. The action is responsible for release PR or publication behavior according to repository release-plz configuration.

## Dependencies

Dependencies are GitHub Actions, `actions/checkout`, rustup/nightly, `release-plz/action`, and the `GITHUB_TOKEN` secret. It also depends on the repository's Cargo metadata and changelog/release configuration consumed by release-plz.

## Integration Points

The workflow bridges CI-tested crate metadata with release automation. It must align with `Cargo.toml` versions, package publish settings, licensing, and any release-plz conventions in the repository.

## Risks

Because the job has write permissions, pinned action integrity and the protected `publish` environment matter. A versioning mistake in manifests or release configuration can produce wrong release PRs. The workflow does not run on pull requests, so release behavior changes need review through file inspection rather than PR execution.

## Test/Build Signals

The primary signal is a successful `release-plz` job on `main`. Secondary signals are successful checkout with full history and nightly installation. Actual crate publishing or release PR creation depends on release-plz output, not on tests in this workflow.
