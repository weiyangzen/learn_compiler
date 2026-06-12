# Research: sources/rust/tests/ui/specialization/auxiliary/specialization_cross_crate.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, static item semantics for `specialization_cross_crate`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 12 functions, 11 impls, 12 statics, 2 traits. Key names: `trait Foo`, `function foo`, `static str`, `impl Foo for T`, `function foo`, `static str`, `impl Foo for T`, `function foo`, `static str`, `impl Foo for (T, U) where T: Clone, U: Clone`, `function foo`, `static str`, `impl Foo for (T, T)`, `function foo`, and 23 more. Important attributes/features: `feature(specialization)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foo`, `foo`, `foo`, `foo`, `foo`, `foo`, `foo`, `foo`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
