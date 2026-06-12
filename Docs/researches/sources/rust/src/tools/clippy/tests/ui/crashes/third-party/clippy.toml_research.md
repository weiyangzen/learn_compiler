# Research: sources/rust/src/tools/clippy/tests/ui/crashes/third-party/clippy.toml
## Purpose
This file is a Clippy configuration fixture centered on the `clippy` scenario. It contains 3 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- configuration key `clippy-feature`

## Control Flow
- Declarative configuration only; behavior is driven by the Clippy test harness reading the keys.

## Dependencies
- Consumed as local Clippy configuration; it has no Rust imports or crate dependencies.

## Integration Points
- Loaded by the adjacent third-party crash fixture directory as Clippy configuration.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.
- Configuration key names and allowlist semantics must stay aligned with the Clippy harness expectations.

## Test/Build Signals
- configuration is consumed by the Clippy test harness rather than compiled as Rust

