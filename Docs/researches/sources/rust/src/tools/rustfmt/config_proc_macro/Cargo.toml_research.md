# Research: sources/rust/src/tools/rustfmt/config_proc_macro/Cargo.toml

## Purpose
This manifest defines the `rustfmt-config_proc_macro` procedural macro crate used by rustfmt config code and tests.

## Important APIs/Data Structures
The package is version `0.3.0`, edition 2021, and declares `[lib] proc-macro = true`. Dependencies are `proc-macro2`, `quote`, and `syn` with a reduced default feature set plus parsing/printing features. The `debug-with-rustfmt` feature enables debug pretty-printing of generated tokens.

## Control Flow
Cargo compiles this crate as a proc-macro dynamic library. The root rustfmt manifest consumes it through a path dependency, and the nested crate can be built/tested independently.

## Dependencies
`syn` parses Rust items, `quote` and `proc-macro2` construct generated token streams, and `serde` is available for dev tests of generated serde impls.

## Integration Points
The macro entrypoints live in `src/lib.rs`, and generated code expects traits and types from rustfmt's config module or test stand-ins.

## Risks
Because generated code references paths such as `crate::config::ConfigType`, downstream call sites must provide the expected module layout. `syn` feature choices are intentionally narrow and may need updates for newer syntax.

## Test/Build Signals
`cargo build --locked` validates proc macro compilation; `cargo test` validates the smoke test and generated token compatibility.
