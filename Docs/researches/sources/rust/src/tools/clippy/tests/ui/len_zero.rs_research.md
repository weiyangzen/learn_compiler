# Research: sources/rust/src/tools/clippy/tests/ui/len_zero.rs

## Purpose
This fixture exercises `len_zero` suggestions for replacing length comparisons with `is_empty`, including arrays, slices, strings, deref chains, traits, macros, constants, and negative cases.

## Important APIs/Data Structures
Primary lint surface: `clippy::const_is_empty`, `clippy::len_without_is_empty`, `clippy::len_zero`, `clippy::needless_ifs`. Functions include `len`, `is_empty`, `deref`, `main`, `test_slice`, `binop_with_macros`, `no_infinite_recursion`, `eq`, plus 1 more. Types include structs `One`, `Wither`, `HasIsEmpty`, `HasWrongIsEmpty`, `DerefToDerefToString`, `DerefToString`, `S`, enums none, and traits `TraitsToo`, `WithIsEmpty`. Macros defined here: `len`, `compare_to`, `zero`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 28); iteration constructs (`for` 6, `while` 1, `loop` 0); macro invocations and macro-generated spans (40 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `core::ops::Deref`, `extern crate core`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
281 source lines; lint attributes mention `clippy::const_is_empty`, `clippy::len_without_is_empty`, `clippy::len_zero`, `clippy::needless_ifs`; no special compiletest directive beyond inline lint attributes.
