# Research: sources/rust/tests/ui/type/pattern_types/derives_fail.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are pattern type constraints. Top-level comments frame the case as: `! Check that pattern types don't implement traits of their base automatically.`; `! Exceptions are Clone and Copy, which have bultin impls for pattern types.`.

## Important APIs/Data Structures
- Important declarations include `struct Nanoseconds` at line 11; `type NanoI32` at line 20; `fn main` at line 22.
- Enabled unstable features include `pattern_types`, `pattern_type_macro`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Conditional expressions contribute branch coercion or expected-type propagation. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_types`, `pattern_type_macro`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=7.
- Representative annotations: error at line 12 (` the trait bound `(i32) is 0..=999999999: Eq` is not satisfied`); error at line 13 (` `(i32) is 0..=999999999` doesn't implement `Debug``); error at line 14 (` the trait bound `(i32) is 0..=999999999: Ord` is not satisfied`); error at line 15 (` the trait bound `(i32) is 0..=999999999: Hash` is not satisfied`); error at line 16 (` the trait bound `(i32) is 0..=999999999: Default` is not satisfied`); error at line 17 (` can't compare `(i32) is 0..=999999999` with `_``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
