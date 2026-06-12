# Research: sources/rust/.github/workflows/dependencies.yml

## Purpose
Scheduled and manual workflow that runs weekly `cargo update` and opens or amends a dependency bump PR.

## Important APIs/Data Structures
Defines jobs `not-waiting-on-bors`, `update`, and `pr`; uses GitHub CLI, jq, rustup, `src/tools/update-lockfile.sh`, artifact upload/download, git commit/push, and PR edit/create commands.

## Control Flow
The first job refuses to proceed if an existing `cargo_update` PR waits on bors. The update job installs the stage0 toolchain, updates lockfiles, uploads artifacts, and the PR job commits them to a force-pushed branch and edits or opens a PR.

## Dependencies
Depends on rust-lang repository ownership, GitHub token permissions, stage0 metadata, Cargo lockfile locations, and GitHub Actions artifacts.

## Integration Points
Automates dependency maintenance for Rust lockfiles and coordinates with bors workflow labels.

## Risks
Force-pushing branch state, missing artifacts, closed PR state, or lockfile path changes can break automation.

## Test/Build Signals
A successful run updates `cargo_update` branch and creates/updates a PR with cargo-update log output.
