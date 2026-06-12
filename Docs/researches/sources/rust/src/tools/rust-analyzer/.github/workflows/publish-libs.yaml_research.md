# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/publish-libs.yaml

## Purpose
This workflow publishes rust-analyzer library crates under `lib/` to crates.io.

## Important APIs/Data Structures
It defines a `publish-libs` job triggered manually or on master pushes touching `lib/**`. It uses `CARGO_REGISTRY_TOKEN` and `cargo-workspaces`.

## Control Flow
The job checks out full history, installs stable Rust and cargo-workspaces, configures git identity, rewrites workspace members to `["lib/*"]`, and runs `cargo workspaces publish --from-git`.

## Dependencies
It depends on crates.io credentials, cargo-workspaces 0.3.6, stable Rust, git metadata, and the workspace layout.

## Integration Points
It bridges repository changes in `lib/` to crates.io publication.

## Risks
Workspace rewriting in CI must match actual library crate layout. `--from-git` assumes tags/metadata are correct. Publishing is irreversible for version numbers.

## Test/Build Signals
Successful cargo-workspaces publish output is the main signal.
