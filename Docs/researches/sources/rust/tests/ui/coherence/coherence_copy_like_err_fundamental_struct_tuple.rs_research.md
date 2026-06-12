# Research: sources/rust/tests/ui/coherence/coherence_copy_like_err_fundamental_struct_tuple.rs

## Purpose
This Rust UI test covers copy-like trait implementation legality and diagnostics. It is a diagnostic regression fixture centered on `foo`, `main`, `MyType`, `MyTrait` and expects diagnostics such as `E0119`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: `MyType`, `MyTrait`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `MyTrait for T`, `MyTrait for lib::MyFundamentalStruct<(MyType,)>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `coherence_copy_like_lib`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; auxiliary crates: coherence_copy_like_lib.rs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `aux-build:coherence_copy_like_lib.rs`. Auxiliary build integration depends on `coherence_copy_like_lib.rs`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `E0119`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `aux-build:coherence_copy_like_lib.rs`. Expected errors: 1 unique diagnostic tokens, including `E0119`.
