# Research: sources/rust/src/tools/clippy/tests/ui/manual_is_variant_and.rs

## Purpose
This fixture tests Clippy recognition of `manual_is_variant_and` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_is_variant_and`, `clippy::redundant_closure`. Functions include `map`, `foo`, `option_methods`, `result_methods`, `main`, `issue15202`, `iad`, `check_option`, plus 5 more. Types include structs `Foo`, enums none, and traits none. Macros defined here: `some_true`, `some_false`, `mac`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 9, `while` 0, `loop` 0); macro invocations and macro-generated spans (24 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `extern crate option_helpers`. depends on compiletest auxiliary crates named by `//@aux-build` directives. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
270 source lines; lint attributes mention `clippy::manual_is_variant_and`, `clippy::redundant_closure`; aux-build directives present.
