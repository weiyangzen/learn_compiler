# Research: sources/rust/tests/ui/stability-attribute/auxiliary/stability_attribute_issue.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability_attribute_issue`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 functions. Key names: `function unstable`, `function unstable_msg`. Important attributes/features: `feature(staged_api)`, `stable(feature = "stable_test_feature", since = "1.2.0")`, `unstable(feature = "unstable_test_feature", issue = "1")`, `unstable(feature = "unstable_test_feature", reason = "message", issue = "2")`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `unstable`, `unstable_msg`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
