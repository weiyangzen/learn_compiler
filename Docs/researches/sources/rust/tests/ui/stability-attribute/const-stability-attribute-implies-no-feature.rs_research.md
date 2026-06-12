# Research: sources/rust/tests/ui/stability-attribute/const-stability-attribute-implies-no-feature.rs

## Purpose
This UI test captures stability attribute checking, stable API exposure, extern item linkage for `const-stability-attribute-implies-no-feature`. The leading source comment states: Tests that despite the `const_foobar` feature being implied by now-stable feature `const_foo`, if `const_foobar` isn't allowed in this crate then an error will be emitted. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 1 function. Key names: `const fn`, `function bar`, `const VAR`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `bar`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate const_stability_attribute_implies`, `use const_stability_attribute_implies::{foo, foobar}`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `ERROR \`foobar\` is not yet stable as a const fn`.
