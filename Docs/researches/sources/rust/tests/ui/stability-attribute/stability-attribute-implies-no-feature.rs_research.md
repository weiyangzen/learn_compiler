# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-implies-no-feature.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-attribute-implies-no-feature`. The leading source comment states: Tests that despite the `foobar` feature being implied by now-stable feature `foo`, if `foobar` isn't allowed in this crate then an error will be emitted. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate stability_attribute_implies`, `use stability_attribute_implies::{foo, foobar}`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR use of unstable library feature \`foobar\``, `ERROR use of unstable library feature \`foobar\``.
