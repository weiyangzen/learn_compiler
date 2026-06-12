# Research: sources/rust/tests/ui/type/type-mismatch.rs

## Purpose
This Rust UI test covers Rust type-system UI behavior. The local stress points are type mismatch reporting.

## Important APIs/Data Structures
- Important declarations include `trait Qux` at line 3; `struct A` at line 4; `struct B` at line 5; `impl Qux` at line 6; `impl Qux` at line 7; `struct Foo` at line 9; `struct foo` at line 11; `struct bar` at line 12; `fn want` at line 14; `fn have_usize` at line 16; `fn have_foo` at line 27; `fn have_foo_foo` at line 38; `fn have_foo_foo_b` at line 51; `fn have_foo_foo_b_a` at line 64; 1 additional item declarations.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
only the Rust standard/prelude surface visible in this source file.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=47.
- Representative annotations: error at line 17 (`mismatched types`); error at line 18 (`mismatched types`); error at line 19 (`mismatched types`); error at line 20 (`mismatched types`); error at line 21 (`mismatched types`); error at line 22 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
