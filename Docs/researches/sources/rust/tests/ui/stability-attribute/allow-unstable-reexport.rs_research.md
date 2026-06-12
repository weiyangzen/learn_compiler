# Research: sources/rust/tests/ui/stability-attribute/allow-unstable-reexport.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `allow-unstable-reexport`. The leading source comment states: Allow an unstable re-export without requiring a feature gate. #94972 It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`. Important attributes/features: `feature(staged_api)`, `stable(feature = "lint_stability", since = "1.0.0")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `stable(feature = "lint_stability", since = "1.0.0")`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate lint_stability`, `extern crate lint_stability_reexport`. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `^ ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``, `ERROR use of unstable library feature \`unstable_test_feature\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
