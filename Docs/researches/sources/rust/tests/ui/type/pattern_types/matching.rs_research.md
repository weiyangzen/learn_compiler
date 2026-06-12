# Research: sources/rust/tests/ui/type/pattern_types/matching.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, pattern type constraints.

## Important APIs/Data Structures
- Important declarations include `struct Thing` at line 9; `impl StructuralPartialEq` at line 11; `impl PartialEq` at line 12; `fn eq` at line 13; `impl Eq` at line 18; `const TWO` at line 20; `const _` at line 22; `fn main` at line 27.
- Enabled unstable features include `pattern_types`, `pattern_type_macro`, `structural_match`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. `match` expressions are part of the control flow and exercise arm unification or pattern typing.

## Dependencies
imports `std::marker::StructuralPartialEq`, `std::pat::pattern_type`; feature gates `pattern_types`, `pattern_type_macro`, `structural_match`; UI-test directives `@ check-pass`, `@ compile-flags: -Zvalidate-mir`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`; `@ compile-flags: -Zvalidate-mir`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.
