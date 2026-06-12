# Research: sources/rust/library/compiler-builtins/crates/libm-macros/tests/enum.rs

## Purpose

This integration test verifies enum-populating attribute macros generated from the shared function list.

## Important APIs/Data Structures

`Identifier` is produced by `#[function_enum(BaseName)]`; `BaseName` is produced by `#[base_name_enum]`. Tests call generated `as_str`, `from_str`, and `base_name` methods.

## Control Flow

The macros expand the initially empty enums. Runtime tests assert that `Sin` and `Sinf` stringify correctly, parse from strings, and collapse to the same base-name enum variant.

## Dependencies

The file depends on `libm-macros` and generated enum implementations from `src/enums.rs`.

## Integration Points

It integrates directly with the macro crate's public attribute APIs and indirectly validates `base_name` normalization for representative f32 and f64 forms.

## Risks

Only a small sample is asserted, so broader variant completeness is covered mostly by macro expansion over `ALL_OPERATIONS` and downstream builds.

## Test/Build Signals

The test signal is `cargo test -p libm-macros --test enum`; failures usually indicate enum expansion, base-name normalization, or string lookup regressions.
