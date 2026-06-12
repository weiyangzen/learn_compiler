# Research: sources/rust-bindgen/clippy.toml

## Purpose
This Clippy configuration enables missing-documentation checks for crate-visible items in rust-bindgen.

## Important APIs/data structures
The only setting is `missing-docs-in-crate-items = true`.

## Control flow
There is no control flow. Clippy reads this TOML during lint execution and applies the configured lint behavior.

## Dependencies
It depends on Clippy's configuration schema supporting `missing-docs-in-crate-items`.

## Integration points
This file influences `cargo clippy` or CI lint runs for the bindgen workspace.

## Risks
Changing or removing the setting changes documentation lint coverage. If Clippy renames the option, the configuration would produce a config read diagnostic.

## Test/build signals
Signals are Clippy runs that either pass with documented crate items or fail on missing documentation.
