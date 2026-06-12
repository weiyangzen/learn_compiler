# Research: sources/rust/tests/ui/associated-type-bounds/entails-sized-dyn-compatibility.rs
## Purpose
This file is a associated type bounds UI test named `entails sized dyn compatibility`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Tr1`, `Tr2`, `ObjTr1`, `ObjTr2`, `ObjTr3`, `ObjTr4`, `ObjTr5`, `ObjTr6`.
- Functions: `foo`, `_assert_dyn_compat_1`, `foo`, `_assert_dyn_compat_2`, `foo`, `_assert_dyn_compat_3`, `foo`, `_assert_dyn_compat_4`, `foo`, `_assert_dyn_compat_5` and 3 more.
- Associated/type aliases: `As1`, `As2`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

