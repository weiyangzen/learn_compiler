# Research: sources/rust/src/tools/clippy/tests/ui/let_underscore_untyped.rs

## Purpose
This fixture tests `let_underscore_untyped` on bare `let _ = ...` statements requiring explicit type annotation, with exceptions for macros, async prototypes, and divergent values.

## Important APIs/Data Structures
Primary lint surface: `clippy::let_underscore_untyped`. Functions include `a`, `b`, `c`, `d`, `e`, `f`, `g`, `dont_lint_proc_macro`, plus 2 more. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (1 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `proc_macros::with_span`, `std::boxed::Box`, `std::fmt::Display`, `std::future::Future`, `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
81 source lines; lint attributes mention `clippy::let_underscore_untyped`; aux-build directives present.
