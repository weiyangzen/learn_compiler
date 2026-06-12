# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/cmp/eq.rs

## Purpose
Generates builtin `Eq` implementations and a hidden assertion method proving all fields implement total equality.

## Important APIs/Data Structures
- `expand_deriving_eq` creates a `TraitDef` for `cmp::Eq`.
- Generated method `assert_fields_are_eq` returns unit and is hidden/inline/coverage-off.
- `cs_total_eq_assert` emits `AssertParamIsEq<FieldTy>` statements.

## Control Flow
The expander sets a def-site span and defines an `Eq` trait impl with one generated assertion method. The combine function runs only on static struct/enum substructures, iterates fields, deduplicates simple type names, and inserts type-only let statements requiring each field type to satisfy `AssertParamIsEq`.

## Dependencies
Uses generic derive framework, `FxHashSet`, `thin_vec`, rustc AST variant data, and helper `assert_ty_bounds` from `deriving/mod.rs`.

## Integration Points
Called by builtin derive dispatch. The generated assertion method is never called but forces type checking of field equality obligations.

## Risks
Substructure assumptions are strict; unexpected dynamic substructures trigger compiler bugs. Deduplication only covers simple paths, so changing it can affect diagnostics or compile-time. The hidden method attributes are part of compile-time and coverage behavior.

## Test/Build Signals
Tests should cover deriving `Eq` for structs/enums/unions where allowed, field-type bounds, duplicate simple field types, hidden assertion method behavior, and coverage/doc output expectations.
