# Research: sources/rust/src/tools/rustfmt/config_proc_macro/tests/smoke.rs

## Purpose
This smoke test verifies that the `config_type` procedural macro can expand a basic enum in a crate that provides the expected `crate::config::ConfigType` trait.

## Important APIs/Data Structures
The test defines a local `config` module with the `ConfigType` trait expected by generated code. Inside `mod tests`, it imports `rustfmt_config_proc_macro::config_type` and annotates enum `Bar`.

## Control Flow
Compilation itself is the test: the annotated enum includes unit variants, a `doc_hint` attribute, and a tuple variant. If macro expansion or generated code is invalid, the test crate fails to compile.

## Dependencies
It depends on the proc macro crate and the local stand-in trait. Serde is available through dev dependencies because generated enum code includes serde impls.

## Integration Points
The file exercises the same macro path rustfmt config enums use, but in isolation from the full rustfmt crate.

## Risks
There are no runtime assertions, so behavior such as `Display`, `FromStr`, serde output, and `stable_variant` results is not verified. The tuple variant is compiled but not exercised.

## Test/Build Signals
Passing `cargo test` for `config_proc_macro` confirms basic macro expansion and type-checking against the expected trait shape.
