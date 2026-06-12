# Research: sources/rust/src/tools/clippy/tests/ui/large_types_passed_by_value.rs

## Purpose
This fixture covers `large_types_passed_by_value` on copyable large structs passed to functions, trait methods, impl methods, and array/tuple parameters while excluding references, mutable references, small values, and public API escape cases.

## Important APIs/Data Structures
Primary lint surface: `clippy::large_types_passed_by_value`. Functions include `small`, `not_copy`, `by_ref`, `mutable`, `bad`, `bad_but_pub`, `self_is_ok`, `other_is_not_ok`, plus 10 more. Types include structs `Large`, `LargeAndCopy`, `Small`, `SmallAndCopy`, `S`, enums none, and traits `LargeTypeDevourer`, `PubLargeTypeDevourer`. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (6 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
74 source lines; lint attributes mention `clippy::large_types_passed_by_value`; stderr normalization directives present; marked `//@no-rustfix`.
