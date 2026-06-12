# Research: sources/rust/compiler/rustc_pattern_analysis/tests/common/mod.rs

## Purpose

This file provides a standalone test harness for `rustc_pattern_analysis`. It defines toy types, a toy `PatCx`, tracing setup, helper constructors, and macros that let tests build `DeconstructedPat` values without depending on rustc THIR.

## Important APIs/Data Structures

- `Ty` models bools, `u8`, tuples, enums, big structs, big enums, and non-exhaustive enums.
- `UNIT` and `NEVER` are reusable toy unit and empty enum types.
- `Ty::sub_tys`, `Ty::is_empty`, `Ty::ctor_set`, and `Ty::write_variant_name` implement type semantics for the tests.
- `Cx` implements `PatCx` with `Error = ()`, `VariantIdx = usize`, and configurable `exhaustive_witnesses`.
- `compute_match_usefulness` wraps the crate entry point and initializes tracing.
- `pat!` and `pats!` macros build nested deconstructed patterns and indexed fields.

## Control Flow

Tests call `pats!(type; patterns...)`, which parses token trees into constructors, recursively parses fields, computes arity and field types with `Ty::sub_tys`, and returns `DeconstructedPat` values. The helper wraps these as match arms and calls the generic usefulness algorithm with a toy `Cx`. Complexity-limit errors are represented by `Err(())`.

## Dependencies

It depends on public crate APIs from `constructor`, `pat`, `usefulness`, `MatchArm`, `PatCx`, and `PrivateUninhabitedField`. It also uses `tracing_subscriber` and `tracing_tree` for optional debug traces.

## Integration Points

`complexity.rs`, `exhaustiveness.rs`, and `intersection.rs` all import this module with `#[macro_use]`. The toy `Cx` is the non-rustc implementation that exercises generic algorithm behavior in fast crate tests.

## Risks

The toy type model is intentionally small and does not cover rustc-only behavior such as slices, refs, unions, deref patterns, hidden variants, private fields, or opaque constants. Macro parsing is custom and can silently encode different semantics from real rustc lowering if extended carelessly. `PatCx::report_mixed_deref_pat_ctors` panics because these tests do not exercise deref-pattern errors.

## Test/Build Signals

All standalone tests depend on this harness compiling. Useful signals include successful parsing of macro patterns, expected debug witness strings, and complexity-limit error behavior. Regressions here often surface as broad failures across all three test files.
