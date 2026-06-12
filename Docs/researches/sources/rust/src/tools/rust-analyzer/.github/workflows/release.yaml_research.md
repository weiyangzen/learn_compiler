# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/release.yaml

## Purpose
This workflow builds, packages, releases, and publishes rust-analyzer binaries and VS Code extensions across supported targets.

## Important APIs/Data Structures
Jobs are matrixed `dist`, special `dist-x86_64-unknown-linux-musl`, and `publish`. Matrix entries define OS, Rust target, VS Code extension target, container, Zig target, and optional PGO workload. Global env controls Rust flags, fetch depth, macOS target, Zig versions, and retries.

## Control Flow
On schedule, manual dispatch, or release/trigger-nightly branch pushes, dist jobs install Node/Rust/toolchains, optionally Zig, run `cargo xtask dist` with PGO/zig options, package VSIX files, run analysis-stats for Linux x64, and upload `dist` artifacts. Publish downloads all artifacts, sets tag (`date` for release branch or `nightly` otherwise), creates a GitHub release through the local action, and publishes VSIX packages to Marketplace/OpenVSX with release/nightly flags.

## Dependencies
It depends on GitHub-hosted runners, manylinux containers, Rust stable, llvm-tools for PGO, Node 22/npm/vsce/ovsx, Zig/cargo-zigbuild for ARM GNU, marketplace secrets, OpenVSX token, and the local github-release action.

## Integration Points
This is the main release automation for rust-analyzer server binaries and editor extensions.

## Risks
Release publishing is credential-heavy and has destructive replacement behavior in the local GitHub release action. Matrix naming must match download artifact names exactly. PGO and container choices are target-specific and can fail with toolchain drift.

## Test/Build Signals
Successful workflow produces dist artifacts for all targets, GitHub release assets, Marketplace/OpenVSX publications, and analysis-stats runs for Linux x64.
