# Research: sources/rustfmt/config_proc_macro/tests/smoke.rs

## Purpose
Provides a compile-time smoke test for the `#[config_type]` proc macro.

## Important APIs/data structures
Defines a local `config::ConfigType` trait matching generated code expectations, imports `rustfmt_config_proc_macro::config_type`, and applies it to enum `Bar`.

## Control flow
The test module does not run assertions; successful compilation of the annotated enum is the test signal.

## Dependencies
Depends on the proc macro crate and a locally defined trait path `crate::config::ConfigType`.

## Integration points
Verifies the generated code can compile in an external crate context with unit variants, a `doc_hint` attribute, and a tuple variant.

## Risks
Smoke coverage is shallow: it does not instantiate values, test serde, test parsing/display, or cover struct/invalid input. `allow(dead_code)` and `allow(unused_imports)` suppress warnings that might otherwise reveal generated API issues.

## Test/build signals
`cargo test` succeeds only if the macro expands and compiles for the sample enum.
