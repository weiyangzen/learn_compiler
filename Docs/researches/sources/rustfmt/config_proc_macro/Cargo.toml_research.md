# Research: sources/rustfmt/config_proc_macro/Cargo.toml

## Purpose
Defines the rustfmt procedural macro crate that generates config type implementations and conditional test attributes.

## Important APIs/data structures
Declares package `rustfmt-config_proc_macro` version `0.3.0`, edition 2021, `proc-macro = true`, dependencies on `proc-macro2`, `quote`, and `syn`, dev-dependency on `serde`, and feature `debug-with-rustfmt`.

## Control flow
Cargo uses this manifest to compile `src/lib.rs` as a proc-macro library. The optional debug feature enables rustfmt pretty-printing of generated tokens.

## Dependencies
Core dependencies support token generation and syn item parsing. `serde` is present for tests/generated impl compatibility.

## Integration points
The main rustfmt crate uses these macros for config enum generation and conditional tests; CI builds/tests this crate separately.

## Risks
The `syn` feature set is intentionally limited but includes `full`; future syntax support may require dependency updates. Proc macro crates have strict host/target behavior in cross-compilation.

## Test/build signals
`cargo test` in this crate runs the smoke test and compile-checks macro expansion.
