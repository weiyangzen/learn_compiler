# Research: sources/rust/tests/ui/stability-attribute/unresolved_stability_lint.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `unresolved_stability_lint`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 impl. Key names: `impl Foo for ()`, `function main`. Important attributes/features: `feature(staged_api)`, `stable(feature = "uwu", since = "1.0.0")`, `unstable(feature = "foo", issue = "none")`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR cannot find trait \`Foo\` in this scope`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
