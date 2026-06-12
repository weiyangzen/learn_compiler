# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-issue-43027.rs

## Purpose
This UI test captures stability attribute checking, stable API exposure, feature gate handling for `stability-attribute-issue-43027`. The leading source comment states: Make sure the field is used to fill the stability cache The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 structs. Key names: `struct A`, `struct B`, `function main`. Important attributes/features: `feature(staged_api)`, `stable(feature = "test", since = "3.3.3")`, `stable(feature = "test", since = "3.3.3")`, `stable(feature = "test", since = "3.3.3")`, `stable(feature = "test", since = "3.3.3")`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
