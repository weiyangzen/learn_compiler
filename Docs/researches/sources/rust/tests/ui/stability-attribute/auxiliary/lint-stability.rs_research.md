# Research: sources/rust/tests/ui/stability-attribute/auxiliary/lint-stability.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, unstable feature gating for `lint-stability`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 3 enums, 27 functions, 2 impls, 3 macros, 13 structs, 4 traits, 2 type aliass. Key names: `function deprecated`, `function deprecated_text`, `function deprecated_future`, `function deprecated_unstable`, `function deprecated_unstable_text`, `function unstable`, `function unstable_text`, `function stable`, `function stable_text`, `struct MethodTester`, `impl MethodTester`, `function method_deprecated`, `function method_deprecated_text`, `function method_deprecated_unstable`, and 40 more. Important attributes/features: `feature(staged_api)`, `feature(associated_type_defaults)`, `stable(feature = "lint_stability", since = "1.0.0")`, `stable(feature = "stable_test_feature", since = "1.0.0")`, `stable(feature = "stable_test_feature", since = "1.0.0")`, `stable(feature = "stable_test_feature", since = "1.0.0")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `unstable(feature = "unstable_test_feature", reason = "text", issue = "none")`, `stable(feature = "rust1", since = "1.0.0")`, `stable(feature = "rust1", since = "1.0.0")`; 55 additional entries omitted from this summary.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `deprecated`, `deprecated_text`, `deprecated_future`, `deprecated_unstable`, `deprecated_unstable_text`, `unstable`, `unstable_text`, `stable`. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_name="lint_stability"`, `crate_type = "lib"`, `feature(staged_api)`, `feature(associated_type_defaults)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
