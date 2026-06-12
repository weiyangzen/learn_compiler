# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/rustdoc.yaml

## Purpose
This workflow builds rust-analyzer documentation and deploys it to GitHub Pages on master pushes.

## Important APIs/Data Structures
It defines one `rustdoc` job with warning-deny `RUSTFLAGS` and `RUSTDOCFLAGS`, plus `ACTIONS_ALLOW_USE_UNSECURE_NODE_VERSION`.

## Control Flow
On master push, PR, or merge group, the job checks out, installs stable Rust, runs `cargo doc --all --no-deps --document-private-items`, and on master push deploys `target/doc` to `gh-pages` using peaceiris/actions-gh-pages.

## Dependencies
It depends on Rust stable, cargo doc, GitHub Pages deploy action, and `GITHUB_TOKEN`.

## Integration Points
It validates docs in PRs and publishes private-item docs from master.

## Risks
Documentation warnings fail the job. The deploy action uses `force_orphan`, replacing branch history. The unsecure Node allowance is a compatibility workaround.

## Test/Build Signals
Success is a clean cargo doc build; master push success also updates the `gh-pages` branch.
