# Research: sources/rust-clippy/tests/ui/crashes/third-party/clippy.toml

## Purpose

This file is a Clippy configuration fixture, not Rust code. It supports the listed third-party crash tests by defining lint configuration values that those tests load from their directory.

## Important APIs/Data Structures

- Configuration keys: `clippy-feature`.
- The file is consumed by Clippy test discovery through directory-local `clippy.toml` lookup.

## Control Flow

- No runtime control flow; compiletest/Clippy loads this TOML before analyzing colocated fixtures.
- Behavior is data-driven by configuration key lookup.

## Dependencies

- No Rust module dependencies are declared.
- The dependency surface is the Clippy configuration loader for directory-local `clippy.toml` files.

## Integration Points

- Lives beside crash regression inputs and is picked up by Clippy as directory-local lint configuration.
- Integration is indirect: Rust files in the same test subtree can depend on these TOML settings during UI runs.

## Risks

- Changing configuration keys can silently affect every colocated crash fixture that relies on directory-local Clippy config.
- Because TOML is not a Rust source, ordinary Rust syntax checks will not catch semantic config drift.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 0.
- Validation is indirect through nearby Rust UI tests that load this config.

