# Research: sources/rustfmt/src/release_channel.rs

## Purpose
This file defines a macro for detecting whether rustfmt is being built in a nightly-like release channel.

## Important APIs/Data Structures
`is_nightly_channel!` is exported with `#[macro_export]`. It reads compile-time `CFG_RELEASE_CHANNEL` and returns true for unset, `nightly`, or `dev`, and false for other channels such as stable or beta.

## Control Flow
The macro expands to an `option_env!` check. If the environment variable is absent, it defaults to true because crates.io installation expects a nightly compiler.

## Dependencies
It uses only Rust's `option_env!` macro. There are no runtime imports.

## Integration Points
Configuration gating code can use this macro to disable unstable options on stable/beta bootstrap builds while allowing nightly/dev behavior.

## Risks
Behavior depends on build-time environment, not runtime. A missing `CFG_RELEASE_CHANNEL` always enables nightly mode, which is intentional for cargo installs but risky if a non-bootstrap build expects stable gating.

## Test/Build Signals
No tests are present. Build signals are compile-time behavior under different `CFG_RELEASE_CHANNEL` values.
