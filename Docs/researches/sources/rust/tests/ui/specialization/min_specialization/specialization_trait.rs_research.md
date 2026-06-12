# Research: sources/rust/tests/ui/specialization/min_specialization/specialization_trait.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, static item semantics for `specialization_trait`. The leading source comment states: Test that `rustc_specialization_trait` requires always applicable impls. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 5 functions, 3 impls, 1 static, 1 trait. Key names: `trait SpecMarker`, `function f`, `impl SpecMarker for &'static u8`, `static u8`, `function f`, `impl SpecMarker for (T, T)`, `function f`, `impl SpecMarker for [T]`, `function f`, `function main`. Important attributes/features: `feature(min_specialization)`, `feature(rustc_attrs)`, `rustc_specialization_trait`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f`, `f`, `f`, `f`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(min_specialization)`, `feature(rustc_attrs)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `^ ERROR cannot specialize`, `^ ERROR specializing impl`, `^ ERROR cannot specialize`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
