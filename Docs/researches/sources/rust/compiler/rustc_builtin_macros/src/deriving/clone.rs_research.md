# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/clone.rs

## Purpose
Generates builtin `Clone` implementations, with optimized trivial-copy forms and special handling for unions.

## Important APIs/Data Structures
- `expand_deriving_clone` selects simple versus field-by-field expansion.
- `cs_clone_simple` generates `*self` plus assertion statements for simple clone cases.
- `cs_clone` reconstructs structs or enum variants by calling `Clone::clone` on each field.
- Uses `TraitDef`, `MethodDef`, `Substructure`, and `assert_ty_bounds` from the generic derive framework.

## Control Flow
The expander checks whether a struct/enum also derives `Copy` and has no type parameters, or whether the item is a union. Simple cases generate an unsafe hidden `TrivialClone` impl and a `Clone` impl whose method returns `*self` after type assertions. Non-simple structs/enums generate a `clone` method that reconstructs the value from cloned fields, choosing struct literal, tuple constructor, or unit path based on variant data.

## Dependencies
Depends on resolver query `has_derive_copy`, rustc AST item/generic/variant structures, `FxHashSet`, `thin_vec`, generic derive helpers, and standard paths under `clone` and `marker`.

## Integration Points
Called by builtin derive dispatch. It shares simple assertions with library marker types like `AssertParamIsClone`, emits `TrivialClone` for library optimization, and relies on generic derive substructure matching for enums.

## Risks
The simple path must not impose `Copy` bounds on generic parameters in cases where `Clone` alone should work. Union handling requires `Copy` assertions rather than field cloning. Adding `TrivialClone` must remain hidden and unsafe as expected by the standard library.

## Test/Build Signals
Tests should cover structs, tuple structs, unit structs, enums, unions, generic clone without copy, derive `Copy, Clone` optimization, field type assertions, and packed-struct bounds.
