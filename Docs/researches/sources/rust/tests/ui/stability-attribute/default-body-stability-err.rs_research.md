# Research: sources/rust/tests/ui/stability-attribute/default-body-stability-err.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, extern item linkage for `default-body-stability-err`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 impls, 1 struct. Key names: `struct Type`, `impl JustTrait for Type`, `impl Equal for Type`, `function neq`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `neq`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate default_body`, `use default_body::{Equal, JustTrait}`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `^ ERROR not all trait items implemented, missing: \`CONSTANT\` [E0046]`, `| ERROR not all trait items implemented, missing: \`fun\` [E0046]`, `| ERROR not all trait items implemented, missing: \`fun2\` [E0046]`, `^ ERROR not all trait items implemented, missing: \`eq\` [E0046]`.
