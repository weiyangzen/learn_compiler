# Research: sources/rust/src/tools/rust-analyzer/.config/nextest.toml

## Purpose
This file configures `cargo nextest` behavior for rust-analyzer tests.

## Important APIs/Data Structures
It uses nextest's TOML schema with profile/settings keys. In this file the configuration is intentionally minimal.

## Control Flow
`cargo nextest run` reads this file automatically from `.config/nextest.toml` and applies configured defaults.

## Dependencies
It depends on cargo-nextest and its configuration schema.

## Integration Points
The main CI workflow installs nextest and runs `cargo nextest run --no-fail-fast --hide-progress-bar`, picking up this config.

## Risks
Minimal config means most behavior follows nextest defaults, which can change between versions. Misconfiguration would affect all nextest-based CI runs.

## Test/Build Signals
The signal is successful `cargo nextest run` in CI and local development.
