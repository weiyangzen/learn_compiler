# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/autopublish.yaml

## Purpose
This workflow publishes rust-analyzer crates from the main workspace to crates.io on release branch pushes or manual dispatch.

## Important APIs/Data Structures
It defines one `publish` job gated to the upstream repository or manual dispatch. It uses `CARGO_REGISTRY_TOKEN` and `RUN_NUMBER`, installs `cargo-workspaces`, rewrites workspace membership, renames crates, and publishes version `0.0.<run_number+133>`.

## Control Flow
The job checks out full history, frees disk space, installs stable Rust and cargo-workspaces, configures git identity, removes `Cargo.lock`, normalizes historical crate names, limits workspace members to `crates/*`, renames crates with `ra_ap_%n`, patches rust-analyzer crate references, and runs `cargo workspaces publish`.

## Dependencies
It depends on GitHub Actions, Rust stable, cargo-workspaces 0.3.6, crates.io credentials, shell tools, and cargo workspace layout.

## Integration Points
This workflow integrates release branch activity with crates.io publication for rust-analyzer crates.

## Risks
It performs broad text and manifest rewrites in the CI workspace before publishing. Token permissions and crate rename assumptions are critical. The scheduled trigger is commented out, so automated cadence depends on pushes/manual dispatch.

## Test/Build Signals
Success is indicated by cargo-workspaces publishing without errors. Failures usually appear as crates.io auth/version conflicts or workspace rewrite issues.
