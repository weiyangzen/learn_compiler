# Research: sources/rust/tests/ui/stability-attribute/const-stability-attribute-implies-missing.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `const-stability-attribute-implies-missing`. The leading source comment states: Tests that `implied_by = "const_bar"` results in an error being emitted if `const_bar` does not exist. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 1 function. Key names: `const fn`, `function foobar`, `const VAR`. Important attributes/features: `feature(staged_api)`, `stable(feature = "stability_attribute_implies", since = "1.0.0")`, `rustc_const_stable(feature = "stability_attribute_implies", since = "1.0.0")`, `stable(feature = "stability_attribute_implies", since = "1.0.0")`, `rustc_const_unstable(feature = "const_foobar", issue = "1", implied_by = "const_bar")`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foobar`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_type = "lib"`, `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR feature \`const_bar\` implying \`const_foobar\` does not exist`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
