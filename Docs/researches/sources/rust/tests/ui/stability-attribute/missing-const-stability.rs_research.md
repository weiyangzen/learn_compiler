# Research: sources/rust/tests/ui/stability-attribute/missing-const-stability.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `missing-const-stability`. The leading source comment states: ok because all users must enable `const_trait_impl` It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 8 consts, 8 functions, 2 impls, 1 struct, 1 trait. Key names: `const fn`, `function foo`, `const fn`, `function bar`, `struct Foo`, `impl Foo`, `const fn`, `function foo`, `const fn`, `function bar`, `const trait`, `trait Bar`, `function fun`, `impl const Bar for Foo`, and 6 more. Important attributes/features: `feature(staged_api)`, `feature(const_trait_impl, rustc_attrs, intrinsics)`, `stable(feature = "stable", since = "1.0.0")`, `stable(feature = "stable", since = "1.0.0")`, `unstable(feature = "unstable", issue = "none")`, `stable(feature = "stable", since = "1.0.0")`, `stable(feature = "stable", since = "1.0.0")`, `unstable(feature = "unstable", issue = "none")`, `stable(feature = "stable", since = "1.0.0")`, `stable(feature = "stable", since = "1.0.0")`, `stable(feature = "stable", since = "1.0.0")`, `stable(feature = "stable", since = "1.0.0")`; 1 additional entries omitted from this summary.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `bar`, `foo`, `bar`, `fun`, `fun`, `size_of_val`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`, `feature(const_trait_impl, rustc_attrs, intrinsics)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `ERROR function has missing const stability attribute`, `ERROR associated function has missing const stability attribute`, `^ ERROR trait has missing const stability attribute`, `^ ERROR function has missing const stability attribute`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
