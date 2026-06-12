# Research: sources/rust/src/tools/clippy/tests/ui/legacy_numeric_constants.rs

## Purpose
This fixture verifies `legacy_numeric_constants` suggestions for `std::{u8,u32,u64,f32,f64}` constants in imports, expressions, macros, modules, and MSRV-gated contexts.

## Important APIs/Data Structures
Primary lint surface: `clippy::legacy_numeric_constants`, `clippy::no_effect`. Functions include `b`, `main`, `ext`, `allow`, `msrv_too_low`, `msrv_juust_right`. Types include structs none, enums none, and traits none. Macros defined here: `b`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (3 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::u8::MIN`, `std::u32::MAX`, `std::{f64, u32}`, `std::u64`, `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
140 source lines; lint attributes mention `clippy::legacy_numeric_constants`, `clippy::no_effect`; aux-build directives present; requires diagnostic level annotations.
