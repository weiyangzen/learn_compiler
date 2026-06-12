# Research: sources/rust/tests/ui/stability-attribute/stability-privacy-interaction.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-privacy-interaction`. The leading source comment states: ! Regression test for issue #38412: interaction between stability attributes and privacy ! ! Tests that the compiler correctly handles the interaction between feature gates It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`. Important attributes/features: `feature(unstable_declared)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate pub_and_stability`, `use pub_and_stability::{Record, Trait, Tuple}`. Crate-level or lint attributes affect compilation: `feature(unstable_declared)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 19 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 19 inline expected-diagnostic marker(s), including `ERROR use of unstable library feature \`unstable_undeclared\``, `ERROR use of unstable library feature`, `ERROR is private`, `ERROR is private`, `ERROR is private`, `ERROR use of unstable library feature`, ... Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
