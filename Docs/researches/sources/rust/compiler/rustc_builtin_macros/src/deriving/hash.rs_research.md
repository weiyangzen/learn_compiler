# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/hash.rs

## Purpose
Generates builtin `Hash` implementations that hash each field and enum discriminant in order.

## Important APIs/Data Structures
- `expand_deriving_hash` builds a `TraitDef` for `hash::Hash`.
- The generated method is `hash<__H: Hasher>(&self, state: &mut __H)`.
- `hash_substructure` emits calls to `Hash::hash(field, state)`.

## Control Flow
The expander defines a method generic `__H: Hasher` and a mutable state argument. The combine function extracts the state expression, emits hash calls for each struct or matching enum-variant field, and for enum discriminants hashes the discriminant before optionally evaluating the generated match expression.

## Dependencies
Uses generic derive framework, `Mutability`, standard paths for `hash::{Hash, Hasher}`, `thin_vec`, and rustc AST statement builders.

## Integration Points
Called by builtin derive dispatch. It relies on the generic engine to supply discriminant substructures for enums and field references for structs/variants.

## Risks
Hash ordering must remain stable: discriminant first for enums, then fields in source order. State argument count is asserted through an internal bug path. Packed structs require copy bounds through the generic engine to avoid unaligned references.

## Test/Build Signals
Tests should cover structs, tuple structs, enums, fieldless variants, generic hasher bounds, packed structs, and hash consistency with derived equality/order expectations.
