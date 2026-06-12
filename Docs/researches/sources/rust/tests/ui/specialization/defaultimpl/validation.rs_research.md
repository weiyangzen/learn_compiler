# Research: sources/rust/tests/ui/specialization/defaultimpl/validation.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, trait solving for `validation`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 4 impls, 2 structs, 1 trait. Key names: `struct S`, `struct Z`, `impl S`, `impl Send for S`, `impl !Send for Z`, `trait Tr`, `impl !Tr for S`, `function main`. Important attributes/features: `feature(negative_impls)`, `feature(specialization)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(negative_impls)`, `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 6 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 6 inline expected-diagnostic marker(s), including `ERROR inherent impls cannot be default`, `^ ERROR impls of auto traits cannot be default`, `^ ERROR impls of auto traits cannot be default`, `| ERROR negative impls cannot be default impls`, `| ERROR \`!Send\` impl requires \`Z: Send\` but the struct it is implemented for does not`, `^ ERROR negative impls cannot be default impls`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
