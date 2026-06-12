# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/cmp/ord.rs

## Purpose
Generates builtin `Ord` implementations by lexicographically comparing fields and enum discriminants.

## Important APIs/Data Structures
- `expand_deriving_ord` builds a `TraitDef` for `cmp::Ord`.
- `cs_cmp` uses `cs_fold` to combine field comparisons.
- Generated method `cmp(&self, other: &Self) -> Ordering` calls `Ord::cmp` on fields.

## Control Flow
The derive definition creates one inline `cmp` method with `FieldlessVariantsStrategy::Unify`. `cs_cmp` folds fields from right to left so the first field becomes the outermost match. Each single field calls `Ord::cmp`; combined expressions match on the later comparison result, continuing only when it is `Ordering::Equal`; fieldless cases return `Equal`.

## Dependencies
Uses generic derive `TraitDef`, `MethodDef`, `cs_fold`, rustc AST builders, `thin_vec`, and standard `cmp::{Ord, Ordering}` paths.

## Integration Points
Called by builtin derive dispatch and used indirectly by `PartialOrd`-like ordering logic. The generic engine supplies enum discriminant comparisons and variant matching.

## Risks
Fold direction affects lexicographic semantics. Enum handling relies on the generic engine's discriminant and match generation. Incorrect `supports_unions` or bounds would allow invalid derives.

## Test/Build Signals
Tests should cover field order, enum variant order, fieldless enums, structs with no fields, generic bounds, and consistency with derived `PartialOrd`/`Eq` behavior.
