# Research: sources/rust/tests/ui/stability-attribute/auxiliary/const-stability-attribute-implies.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `const-stability-attribute-implies`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 2 functions. Key names: `const fn`, `function foo`, `const fn`, `function foobar`. Important attributes/features: `feature(staged_api)`, `stable(feature = "stability_attribute_implies", since = "1.0.0")`, `rustc_const_stable(feature = "stability_attribute_implies", since = "1.0.0")`, `stable(feature = "stability_attribute_implies", since = "1.0.0")`, `rustc_const_stable(feature = "const_foo", since = "1.62.0")`, `stable(feature = "stability_attribute_implies", since = "1.0.0")`, `rustc_const_unstable(feature = "const_foobar", issue = "1", implied_by = "const_foo")`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foo`, `foobar`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_type = "lib"`, `feature(staged_api)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
