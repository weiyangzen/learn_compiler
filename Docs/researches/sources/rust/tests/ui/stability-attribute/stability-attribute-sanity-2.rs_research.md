# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-sanity-2.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-attribute-sanity-2`. The leading source comment states: More checks that stability attributes are used correctly It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions. Key names: `function f1`, `function f2`, `function f3`, `function main`. Important attributes/features: `feature(staged_api)`, `stable(feature = "stable_test_feature", since = "1.0.0")`, `stable(feature = "a", feature = "b", since = "1.0.0")`, `stable(feature = "a", sinse = "1.0.0")`, `unstable(feature = "a", issue = "no")`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f1`, `f2`, `f3`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `ERROR malformed \`stable\` attribute input [E0538]`, `ERROR malformed \`stable\` attribute input [E0539]`, `^ ERROR \`issue\` must be a non-zero numeric string or "none"`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
