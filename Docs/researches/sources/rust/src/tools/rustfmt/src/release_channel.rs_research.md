# Research: sources/rust/src/tools/rustfmt/src/release_channel.rs

## Purpose
This file defines the macro that determines whether rustfmt is being built for a nightly-like release channel.

## Important APIs/data structures
`is_nightly_channel!` expands to a compile-time check of `option_env!("CFG_RELEASE_CHANNEL")`.

## Control flow
The macro returns true when the environment variable is absent, `nightly`, or `dev`; it returns false for stable and beta.

## Dependencies
It depends only on the compile-time environment variable set by rustc bootstrap.

## Integration points
Configuration code uses this macro to gate unstable rustfmt options depending on the build channel.

## Risks
Cargo-installed builds without `CFG_RELEASE_CHANNEL` default to nightly behavior by design. Any change in bootstrap environment naming would affect unstable option gating.

## Test/build signals
Signals are build-time tests or configuration tests run with different `CFG_RELEASE_CHANNEL` values and checks that unstable options are accepted or rejected appropriately.
