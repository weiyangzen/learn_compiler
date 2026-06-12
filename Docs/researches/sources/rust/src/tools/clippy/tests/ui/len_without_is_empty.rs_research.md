# Research: sources/rust/src/tools/clippy/tests/ui/len_without_is_empty.rs

## Purpose
This fixture tests `len_without_is_empty` across public structs, impls, traits, const fns, visibility boundaries, return-type mismatches, extension traits, and macro-derived shapes.

## Important APIs/Data Structures
Primary lint surface: `clippy::len_without_is_empty`. Functions include `len`, `irrelevant`, `is_empty`, `async_task`, `lookup_content`, `main`. Types include structs `PubOne`, `PubAllowed`, `PubAllowedFn`, `PubAllowedStruct`, `HasIsEmpty`, `HasWrongIsEmpty`, `MismatchedSelf`, `NotPubOne`, plus 25 more, enums none, and traits `PubTraitsToo`, `TraitsToo`, `WithIsEmpty`, `Empty`, `InheritingEmpty`, `Foo`, `DependsOnFoo`, `TestResource`. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 2); iteration constructs (`for` 6, `while` 0, `loop` 0); macro invocations and macro-generated spans (5 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
488 source lines; lint attributes mention `clippy::len_without_is_empty`; no special compiletest directive beyond inline lint attributes.
