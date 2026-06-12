# Research: sources/rust/src/tools/clippy/tests/ui/manual_ignore_case_cmp.rs

## Purpose
This fixture tests Clippy recognition of `manual_ignore_case_cmp` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::deref_addrof`, `clippy::manual_ignore_case_cmp`, `clippy::op_ref`, `clippy::ptr_arg`, `clippy::short_circuit_statement`, `clippy::unnecessary_operation`. Functions include `main`, `variants`, `unsupported`, `char`, `u8`, `ref_str`, `ref_ref_str`, `string`, plus 9 more. Types include structs `S`, enums none, and traits none. Macros defined here: `dot_inner`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 4); macro invocations and macro-generated spans (3 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::ffi::{OsStr, OsString}`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
182 source lines; lint attributes mention `clippy::deref_addrof`, `clippy::manual_ignore_case_cmp`, `clippy::op_ref`, `clippy::ptr_arg`, `clippy::short_circuit_statement`, `clippy::unnecessary_operation`; no special compiletest directive beyond inline lint attributes.
