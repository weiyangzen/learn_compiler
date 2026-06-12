# Research: sources/rust/tests/ui/stability-attribute/auxiliary/default_body.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, unstable feature gating for `default_body`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 const, 4 functions, 2 traits. Key names: `trait JustTrait`, `const CONSTANT`, `function fun`, `function fun2`, `trait Equal`, `function eq`, `function neq`. Important attributes/features: `feature(staged_api, rustc_attrs)`, `stable(feature = "stable_feature", since = "1.0.0")`, `stable(feature = "stable_feature", since = "1.0.0")`, `stable(feature = "stable_feature", since = "1.0.0")`, `rustc_default_body_unstable(feature = "constant_default_body", issue = "none")`, `rustc_default_body_unstable(feature = "fun_default_body", issue = "none")`, `stable(feature = "stable_feature", since = "1.0.0")`, `rustc_default_body_unstable(feature = "fun_default_body", issue = "none", reason = "reason")`, `stable(feature = "stable_feature", since = "1.0.0")`, `rustc_must_implement_one_of(eq, neq)`, `stable(feature = "stable_feature", since = "1.0.0")`, `rustc_default_body_unstable(feature = "eq_default_body", issue = "none")`; 2 additional entries omitted from this summary.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `fun`, `fun2`, `eq`, `neq`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_type = "lib"`, `feature(staged_api, rustc_attrs)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
