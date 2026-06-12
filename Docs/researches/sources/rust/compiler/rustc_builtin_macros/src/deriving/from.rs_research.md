# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/from.rs

## Purpose
Generates builtin `From` implementations for single-field structs and tuple structs.

## Important APIs/Data Structures
- `expand_deriving_from` is the derive entry point.
- It constructs a `TraitDef` for `convert::From<FieldTy>`.
- The generated method is `fn from(value: FieldTy) -> Self`.
- Uses `DummyResult::raw_expr` for recovery after invalid field-count diagnostics.

## Control Flow
The expander requires an item and accepts only structs with exactly one field. Wrong field counts and enum/union targets emit diagnostics but still create an error type to continue expansion. The generated body constructs `Self { field: value }` for named-field structs or `Self(value)` for tuple structs through the generic derive static-struct path.

## Dependencies
Uses rustc AST item/variant data, `MultiSpan`, generic derive types, `pathvec_std!`, `thin_vec`, and local diagnostics.

## Integration Points
Called by builtin derive dispatch. It uses the generic derive engine mostly for impl/generic/bound construction while providing its own single-field construction logic.

## Risks
Only one-field structs are supported; invalid targets must not cause internal bugs after diagnostics. Named-field construction assumes the sole field has an identifier, and tuple construction assumes tuple variant data. `skip_path_as_bound` is true because the input field type should not be required to implement `From`.

## Test/Build Signals
Tests should cover named and tuple single-field structs, unit and multi-field structs, enums/unions rejection, generic single-field structs, visibility, const derive mode, and diagnostics spans on both attribute and item name.
