# Research: sources/rust/src/tools/clippy/tests/ui/manual_find_fixable.rs

## Purpose
This fixture tests Clippy recognition of `manual_find` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_find`, `clippy::needless_return`, `clippy::uninlined_format_args`. Functions include `lookup`, `with_pat`, `with_struct`, `with_tuple_struct`, `should_keep`, `with_method_call`, `with_closure`, `with_closure2`, plus 19 more. Types include structs `Data`, `Tuple`, `A`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 25); iteration constructs (`for` 24, `while` 0, `loop` 0); macro invocations and macro-generated spans (4 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::collections::HashMap`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
275 source lines; lint attributes mention `clippy::manual_find`, `clippy::needless_return`, `clippy::uninlined_format_args`; no special compiletest directive beyond inline lint attributes.
