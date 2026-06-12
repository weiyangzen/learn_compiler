# Research: sources/rust/tests/ui/specialization/specialization-default-items-drop-coherence.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, drop order and destructors for `specialization-default-items-drop-coherence`. The leading source comment states: Should fail. Default items completely drop candidates instead of ambiguity, which is unsound during coherence, since coherence requires completeness. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 3 impls, 2 traits, 5 type aliass. Key names: `trait Default`, `type alias Id`, `impl Default for T`, `type alias Id`, `trait Overlap`, `type alias Assoc`, `impl Overlap for u32`, `type alias Assoc`, `impl Overlap for <u32 as Default>::Id`, `type alias Assoc`, `function main`. Important attributes/features: `feature(specialization)`, `allow(incomplete_features)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`, `allow(incomplete_features)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR conflicting implementations of trait \`Overlap\` for type \`u32\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
