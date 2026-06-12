# Research: sources/rust/library/compiler-builtins/crates/libm-macros/Cargo.toml

## Purpose

This manifest declares `libm-macros` as the workspace procedural macro crate that expands operation metadata into enums and callback macro invocations.

## Important APIs/Data Structures

The important package settings are `proc-macro = true`, edition 2024, private publishing, and workspace dependencies on `api-list-common`, `heck`, `proc-macro2`, `quote`, and `syn` with `full`, `extra-traits`, and `visit-mut` features.

## Control Flow

Cargo builds this crate as a proc-macro dylib. Downstream crates invoke its attribute and function-like macros at compile time, so dependency feature selection controls available parsing and token rewriting capabilities.

## Dependencies

The manifest depends on workspace-managed versions and enables rust lint `unexpected_cfgs` for test-only `f16_enabled` and `f128_enabled` cfg names.

## Integration Points

It integrates with crates that need operation enumeration, including `libm-test`, `util`, and the macro crate's own integration tests.

## Risks

Removing `syn` features would break parsing of enum items, expressions, match arms, or mutable token visitors. Missing cfg declarations would create noisy warnings during macro tests.

## Test/Build Signals

Build signals are `cargo test -p libm-macros` and successful dependent crate builds that expand `for_each_function`, `function_enum`, and `base_name_enum`.
