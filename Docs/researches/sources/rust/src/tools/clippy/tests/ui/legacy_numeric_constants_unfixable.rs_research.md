# Research: sources/rust/src/tools/clippy/tests/ui/legacy_numeric_constants_unfixable.rs

## Purpose
This fixture captures unfixable or non-rustfixable `legacy_numeric_constants` cases involving aliases, glob imports, macro paths, generated spans, and ambiguous replacements.

## Important APIs/Data Structures
Primary lint surface: `clippy::legacy_numeric_constants`, `clippy::no_effect`. Functions include `main`, `ext`, `msrv_too_low`, `msrv_juust_right`, `issue15805`. Types include structs none, enums none, and traits none. Macros defined here: `b`, `foo`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (3 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::u128 as _`, `std::u32`, `std::u32::MAX`, `std::u8::MIN`, `std::f32::MIN_POSITIVE`, `std::f64`, `std::i16::*`, `std::u64`, `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive; auxiliary macro/proc-macro crates affect spans and expansion context; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
90 source lines; lint attributes mention `clippy::legacy_numeric_constants`, `clippy::no_effect`; aux-build directives present; marked `//@no-rustfix`; requires diagnostic level annotations.
