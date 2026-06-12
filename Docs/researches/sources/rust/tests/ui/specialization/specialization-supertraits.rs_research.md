# Research: sources/rust/tests/ui/specialization/specialization-supertraits.rs

## Purpose
This UI test captures specialization/default impl selection, trait solving, feature gate handling for `specialization-supertraits`. The leading source comment states: Test that you can specialize via an explicit trait hierarchy FIXME: this doesn't work yet... The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 impls, 3 traits. Key names: `trait Parent`, `trait Child`, `trait Foo`, `impl Foo for T`, `impl Foo for T`, `function main`. Important attributes/features: `feature(specialization)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
