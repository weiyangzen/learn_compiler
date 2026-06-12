# Research: sources/rust/src/tools/rustfmt/config_proc_macro/src/lib.rs

## Purpose
This file defines the procedural macro crate entrypoints used by rustfmt for config enum generation and channel-dependent test gating.

## Important APIs/Data Structures
Exported proc-macro attributes are `config_type`, `nightly_only_test`, `stable_only_test`, and `rustfmt_only_ci_test`. The crate sets `recursion_limit = "256"` and declares internal modules for attribute parsing, config type expansion, enum/struct handling, and utilities.

## Control Flow
`config_type` parses input as `syn::Item`, delegates expansion, optionally prints formatted generated code under the debug feature, and returns tokens. The test-gating macros inspect compile-time environment variables `CFG_RELEASE_CHANNEL` and `RUSTFMT_CI` to either return the input, return an empty stream, or prepend `#[ignore]`.

## Dependencies
It depends on `proc_macro`, `syn`, `std::str::FromStr`, and internal modules. Debug output can invoke rustfmt through `utils`.

## Integration Points
The root rustfmt crate uses these macros for config code and tests. CI sets `RUSTFMT_CI=1`, changing behavior of `rustfmt_only_ci_test`.

## Risks
Environment checks happen at macro crate compile time, so stale builds or unexpected environment values can include, exclude, or ignore tests incorrectly. Empty token streams can hide tests on unsupported channels.

## Test/Build Signals
The nested crate smoke test validates `config_type`; root rustfmt tests validate the channel-gating attributes in realistic contexts.
