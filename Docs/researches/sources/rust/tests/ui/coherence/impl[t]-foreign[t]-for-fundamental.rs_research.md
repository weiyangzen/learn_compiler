# Research: sources/rust/tests/ui/coherence/impl[t]-foreign[t]-for-fundamental.rs

## Purpose
This Rust UI test covers trait implementation coherence and overlap diagnostics. It is a diagnostic regression fixture centered on `main`, `Local` and expects diagnostics such as `type parameter `T` must be used as the type parameter for some local type`, `type parameter `B` must be used as the type parameter for some local type`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Local`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Remote1<T> for Box<T>`, `Remote1<A> for &'a B`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `lib::*`, `std::rc::Rc`, `coherence_lib`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; auxiliary crates: coherence_lib.rs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `compile-flags:--crate-name=test`, `aux-build:coherence_lib.rs`. Auxiliary build integration depends on `coherence_lib.rs`. Rustc invocation integration is visible through `compile-flags:--crate-name=test`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `type parameter `T` must be used as the type parameter for some local type`, `type parameter `B` must be used as the type parameter for some local type`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `compile-flags:--crate-name=test`, `aux-build:coherence_lib.rs`. Rustc/environment flags: `compile-flags:--crate-name=test`. Expected errors: 2 unique diagnostic tokens, including `type parameter `T` must be used as the type parameter for some local type`, `type parameter `B` must be used as the type parameter for some local type`.
