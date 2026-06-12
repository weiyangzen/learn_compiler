# Research: sources/rust/tests/ui/type/pattern_types/matching_fail.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, pattern type constraints.

## Important APIs/Data Structures
- Important declarations include `const THREE` at line 5; `const _` at line 7; `const _` at line 13; `const _` at line 19; `fn main` at line 25.
- Enabled unstable features include `pattern_types`, `pattern_type_macro`, `structural_match`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. `match` expressions are part of the control flow and exercise arm unification or pattern typing. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_types`, `pattern_type_macro`, `structural_match`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 9 (`non-structural type`); error at line 15 (`mismatched types`); error at line 21 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
