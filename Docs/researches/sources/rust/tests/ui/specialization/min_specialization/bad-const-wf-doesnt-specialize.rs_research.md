# Research: sources/rust/tests/ui/specialization/min_specialization/bad-const-wf-doesnt-specialize.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, derive input validation for `bad-const-wf-doesnt-specialize`. The leading source comment states: An impl that has an erroneous const substitution should not specialize one that is well-formed. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 consts, 1 function, 2 impls, 1 struct. Key names: `struct S`, `const L`, `impl Copy for S<N>`, `const N`, `impl Copy for S<M>`, `const M`, `function main`. Important attributes/features: `feature(min_specialization)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(min_specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR: conflicting implementations of trait \`Copy\` for type \`S<_>\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
