# Research: sources/rust/tests/ui/specialization/feature-gate-specialization.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, const evaluation and const contexts for `feature-gate-specialization`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 5 functions, 2 impls, 2 traits, 2 type aliass. Key names: `trait Trait`, `type alias Ty`, `const CT`, `function fn_`, `impl Trait for T`, `type alias Ty`, `const CT`, `function fn_`, `trait OtherTrait`, `function fn_`, `impl OtherTrait for T`, `function fn_`, `function main`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `fn_`, `fn_`, `fn_`, `fn_`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `ERROR specialization is experimental`, `ERROR specialization is experimental`, `ERROR specialization is experimental`, `ERROR specialization is experimental`.
