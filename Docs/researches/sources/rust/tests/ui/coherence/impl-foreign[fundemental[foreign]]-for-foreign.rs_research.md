# Research: sources/rust/tests/ui/coherence/impl-foreign[fundemental[foreign]]-for-foreign.rs

## Purpose
This Rust UI test covers orphan-rule and foreign-impl coherence diagnostics. It is a diagnostic regression fixture centered on `main`, `Local`, `Local1` and expects diagnostics such as `only traits defined in the current crate`, `E0117`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Local`, `Local1`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Remote1<Box<String>> for i32`, `Remote1<Box<Rc<i32>>> for f64`, `Remote1<Box<Rc<T>>> for f32`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `lib::*`, `std::rc::Rc`, `coherence_lib`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; auxiliary crates: coherence_lib.rs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `compile-flags:--crate-name=test`, `aux-build:coherence_lib.rs`. Auxiliary build integration depends on `coherence_lib.rs`. Rustc invocation integration is visible through `compile-flags:--crate-name=test`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `only traits defined in the current crate`, `E0117`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `compile-flags:--crate-name=test`, `aux-build:coherence_lib.rs`. Rustc/environment flags: `compile-flags:--crate-name=test`. Expected errors: 2 unique diagnostic tokens, including `only traits defined in the current crate`, `E0117`.
