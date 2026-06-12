# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/bounds.rs

## Purpose
Provides builtin derive implementations for marker traits whose impls require bounds but no generated methods: `Copy` and `ConstParamTy_`.

## Important APIs/Data Structures
- `expand_deriving_copy` builds a `TraitDef` for `marker::Copy`.
- `expand_deriving_const_param_ty` builds a `TraitDef` for `marker::ConstParamTy_` with an additional `cmp::Eq` bound.
- Both use the generic derive engine's `TraitDef`.

## Control Flow
Each expander creates a `TraitDef` with no methods or associated types and calls `trait_def.expand`. `Copy` supports unions; `ConstParamTy_` does not and adds `Eq` as an additional bound. Both propagate const-derive state and staged API feature state.

## Dependencies
Uses `rustc_ast::{MetaItem, Safety}`, `ExtCtxt`, `Annotatable`, `path_std!`, and `deriving::generic` types.

## Integration Points
Called through the builtin derive registry. The generic derive engine generates the actual impl item, generic bounds, attributes, and union validation.

## Risks
Marker derive behavior is mostly in generic bound generation. Incorrect `supports_unions`, `needs_copy_as_bound_if_packed`, or `additional_bounds` settings would alter trait legality. `ConstParamTy_` depends on internal trait naming.

## Test/Build Signals
Tests should cover deriving `Copy` for structs/enums/unions, deriving `ConstParamTy` only on supported targets, generic bound generation, const derive mode, and staged API attributes in core/std.
