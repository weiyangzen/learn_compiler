# Research: sources/rust-bindgen/dist-workspace.toml

## Purpose
This file configures cargo-dist packaging and CI planning for rust-bindgen distribution artifacts.

## Important APIs/data structures
It declares a single workspace member `cargo:.`, sets `cargo-dist-version = "0.28.0"`, selects GitHub CI, shell installers, release targets, PR planning mode, no updater, and `CARGO_HOME` install path. It also maps selected targets to custom GitHub runners.

## Control flow
There is no runtime control flow. cargo-dist reads the TOML to plan, build, and generate release workflow artifacts.

## Dependencies
It depends on cargo-dist's configuration schema, GitHub Actions, and target triples for Apple, Linux, and Windows builds.

## Integration points
This integrates bindgen release packaging with GitHub-hosted runners and target-specific runner selection.

## Risks
Incorrect runner mapping or target triples can break release builds. `dist = false` means package selection behavior must be understood before assuming binaries are emitted.

## Test/build signals
Signals are successful cargo-dist planning on PRs and successful release workflow generation/builds for configured targets.
