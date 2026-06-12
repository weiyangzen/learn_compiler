# Research: sources/rust/src/tools/clippy/tests/ui/manual_is_multiple_of.rs

## Purpose
This fixture tests Clippy recognition of `manual_is_multiple_of` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_is_multiple_of`. Functions include `main`, `f`, `g`, `needs_deref`, `closures`, `any_rem`, `foo`, `generate_primes`, plus 2 more. Types include structs `Wrapper`, enums none, and traits none. Macros defined here: `dot_0`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 4); iteration constructs (`for` 0, `while` 3, `loop` 0); macro invocations and macro-generated spans (4 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
depends on compiletest auxiliary crates named by `//@aux-build` directives. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
119 source lines; lint attributes mention `clippy::manual_is_multiple_of`; aux-build directives present.
