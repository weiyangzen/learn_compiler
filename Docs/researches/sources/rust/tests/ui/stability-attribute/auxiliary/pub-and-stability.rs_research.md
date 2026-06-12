# Research: sources/rust/tests/ui/stability-attribute/auxiliary/pub-and-stability.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, unstable feature gating for `pub-and-stability`. The leading source comment states: This crate attempts to enumerate the various scenarios for how a type can define fields and methods with various visibilities and stabilities. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 23 functions, 6 impls, 1 mod, 2 structs, 1 trait, 3 type aliass. Key names: `mod m`, `struct Record`, `struct Tuple`, `impl Record`, `function new`, `impl Tuple`, `function new`, `trait Trait`, `type alias Type`, `function stable_trait_method`, `function unstable_undeclared_trait_method`, `function unstable_declared_trait_method`, `impl Trait for Record`, `type alias Type`, and 22 more. Important attributes/features: `feature(staged_api)`, `stable(feature = "unit_test", since = "1.0.0")`, `stable(feature = "unit_test", since = "1.0.0")`, `stable(feature = "unit_test", since = "1.0.0")`, `stable(feature = "unit_test", since = "1.0.0")`, `unstable(feature = "unstable_declared", issue = "38412")`, `unstable(feature = "unstable_undeclared", issue = "38412")`, `unstable(feature = "unstable_undeclared", issue = "38412")`, `unstable(feature = "unstable_declared", issue = "38412")`, `stable(feature = "unit_test", since = "1.0.0")`, `stable(feature = "unit_test", since = "1.0.0")`, `stable(feature = "unit_test", since = "1.0.0")`; 20 additional entries omitted from this summary.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `new`, `new`, `stable_trait_method`, `unstable_undeclared_trait_method`, `unstable_declared_trait_method`, `stable_trait_method`, `unstable_undeclared_trait_method`, `unstable_declared_trait_method`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
