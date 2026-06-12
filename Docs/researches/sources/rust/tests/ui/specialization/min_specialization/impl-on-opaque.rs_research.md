# Research: sources/rust/tests/ui/specialization/min_specialization/impl-on-opaque.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, default item behavior for `impl-on-opaque`. The leading source comment states: Test that specializing on opaque types is allowed The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 6 functions, 4 impls, 2 traits, 1 type alias. Key names: `trait SpecTrait`, `function f`, `impl SpecTrait<U> for ()`, `function f`, `type alias Opaque`, `trait Tuple`, `impl Tuple for ()`, `impl SpecTrait<Opaque> for ()`, `function f`, `impl SpecTrait<u32> for ()`, `function f`, `function foo`, `function main`. Important attributes/features: `feature(min_specialization, type_alias_impl_trait)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f`, `f`, `f`, `f`, `foo`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(min_specialization, type_alias_impl_trait)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
