# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-sanity-3.rs

## Purpose
This UI test captures stability attribute checking, stable API exposure, macro expansion spans for `stability-attribute-sanity-3`. The leading source comment states: More checks that stability attributes are used correctly It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 macro. Key names: `macro mac`, `function main`. Important attributes/features: `feature(staged_api)`, `stable(feature = "stable_test_feature", since = "1.0.0")`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `ERROR macro has missing stability attribute`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
