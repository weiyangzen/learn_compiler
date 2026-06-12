# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-implies-using-unstable.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-attribute-implies-using-unstable`. The leading source comment states: Tests that the use of `implied_by` in the `#[unstable]` attribute results in a diagnostic mentioning partial stabilization and that given the implied unstable feature is used (there is a `foobar` call), that the compiler suggests changing to that feature and doesn't error about its It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`. Important attributes/features: `deny(stable_features)`, `feature(foo)`, `unstable`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate stability_attribute_implies`, `use stability_attribute_implies::{foo, foobar}`. Crate-level or lint attributes affect compilation: `deny(stable_features)`, `feature(foo)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR the feature \`foo\` has been partially stabilized since 1.62.0 and is succeeded by the feature`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
