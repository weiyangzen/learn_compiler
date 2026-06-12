# Research: sources/rust/tests/ui/stability-attribute/generics-default-stability.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, unstable feature gating for `generics-default-stability`. The leading source comment states: Instability is not enforced for generic type parameters used in public fields. Note how the unstable type default `usize` leaks, and can be used without the 'unstable_default' feature. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 2 impls, 2 structs. Key names: `struct R`, `impl Trait1 for S`, `function foo`, `struct S`, `impl Trait3<usize> for S`, `function foo`, `function main`. Important attributes/features: `feature(unstable_default6)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate unstable_generic_param`, `use unstable_generic_param::*`. Crate-level or lint attributes affect compilation: `feature(unstable_default6)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 68 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 68 inline expected-diagnostic marker(s), including `ERROR use of unstable library feature \`unstable_default\``, `ERROR use of unstable library feature \`unstable_default\``, `ERROR use of unstable library feature \`unstable_default\``, `ERROR use of unstable library feature \`unstable_default\``, `ERROR use of unstable library feature \`unstable_default\``, `ERROR use of unstable library feature \`unstable_default\``, ... Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
