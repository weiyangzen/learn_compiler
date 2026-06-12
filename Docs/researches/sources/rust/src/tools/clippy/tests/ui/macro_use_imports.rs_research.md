# Research: sources/rust/src/tools/clippy/tests/ui/macro_use_imports.rs

## Purpose
This fixture checks `macro_use_imports` suggestions for replacing `#[macro_use] extern crate` access with explicit `use` imports, including nested macro paths and derive macros.

## Important APIs/Data Structures
Primary lint surface: `clippy::macro_use_imports`, `clippy::single_component_path_imports`. Functions include `test`, `main`. Types include structs `Test`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (8 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `mac`, `mini_mac`, `mac::inner`, `mac::inner::nested`, `a as b`, `extern crate macro_use_helper as mac`, `extern crate proc_macro_derive as mini_mac`. depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
51 source lines; lint attributes mention `clippy::macro_use_imports`, `clippy::single_component_path_imports`; aux-build directives present; bitwidth-specific ignore directive present.
