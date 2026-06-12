# Research: sources/rust/tests/ui/stability-attribute/auxiliary/lint-stability-reexport.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `lint-stability-reexport`. The leading source comment states: Re-exporting without enabling the feature "unstable_test_feature" in this crate The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
No reusable API surface is defined; the file relies on top-level expressions, imports, attributes, or deliberately malformed code to exercise diagnostics. Important attributes/features: `feature(staged_api)`, `stable(feature = "lint_stability", since = "1.0.0")`, `unstable(feature = "unstable_test_feature", issue = "none")`.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input.

## Dependencies
Explicit dependencies/imports: `extern crate lint_stability`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`, `feature(staged_api)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
