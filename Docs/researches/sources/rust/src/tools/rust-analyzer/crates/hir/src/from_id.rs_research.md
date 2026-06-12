# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/from_id.rs

## Purpose

This file centralizes conversions between lower-level `hir_def` IDs and high-level `hir` code-model wrapper types. It exists as a utility layer while the HIR crate is split across multiple lower-level crates. The conversions allow code to move between stable public wrappers and internal IDs without scattering boilerplate across the crate.

The file also handles fallible conversions for wrappers that may represent synthetic builtin derive entities that do not have ordinary `hir_def` IDs.

## Important APIs/Data Structures

- The `from_id!` macro generates symmetric `From<Id> for Wrapper` and `From<Wrapper> for Id` implementations for simple newtype wrappers.
- Simple conversions cover crates, modules, structs, unions, enums, type aliases, traits, statics, consts, functions, impls, type/const/lifetime params, macros, extern crates, and extern blocks.
- Manual conversions handle enums and sum types such as `Adt`, `Variant`, `GenericParam`, `ModuleDef`, `DefWithBody`, `AssocItem`, `GenericDef`, `ItemInNs`, `BuiltinType`, `Function`, and `Impl`.
- Fallible conversions are implemented for `ModuleDef -> ModuleDefId`, `DefWithBody -> DefWithBodyId`, `GenericDef -> GenericDefId`, `AssocItem -> GenericDefId`, `ExpressionStoreOwner -> ExpressionStoreOwnerId`, `Function -> FunctionId`, and `Impl -> ImplId`.

The file bridges `AnyFunctionId` and `AnyImplId`, which can represent builtin derive generated items as well as ordinary IDs.

## Control Flow

Most conversions are direct field wrapping or unwrapping. Sum-type conversions match on the source enum and construct the corresponding target enum variant. For example, `AdtId` maps to `Adt::Struct`, `Adt::Union`, or `Adt::Enum`; `ModuleDefId` maps to a matching `ModuleDef`; and `AssocItemId` maps to a high-level associated item wrapper.

Fallible conversions return `Err(())` when a high-level wrapper cannot be represented as the requested lower-level ID. The main cases are builtin derive functions and impls, which live in `AnyFunctionId::BuiltinDeriveImplMethod` and `AnyImplId::BuiltinDeriveImplId` rather than ordinary `FunctionId` or `ImplId`.

`Field` conversion preserves both parent `VariantId` and local field ID. `Local` and `Label` conversions combine an owner ID with the local binding or label ID.

## Dependencies

The file depends on `hir_def` IDs for ADTs, associated items, builtin derives, bodies, expression store owners, fields, functions, generics, impls, module definitions, variants, bindings, and labels. It depends on `hir_ty::next_solver::AnyImplId` for the high-level impl wrapper. It uses `base_db::Crate` and `hir_def::builtin_type::BuiltinType` through conversions.

Within the `hir` crate, it depends on code-model wrapper types such as `Adt`, `Function`, `Impl`, `ModuleDef`, `GenericDef`, `Variant`, `Field`, `Local`, `Label`, `ItemInNs`, and `ExpressionStoreOwner`.

## Integration Points

This module is a foundational glue layer used wherever high-level APIs need to call lower-level database queries or lower-level results need to be returned as public HIR wrappers. It is especially important for diagnostics, display, attributes, and source mapping, all of which frequently convert IDs into wrapper objects.

The fallible conversions encode the boundary between real source-backed definitions and generated builtin derive artifacts. Callers that require real `hir_def` IDs must handle `Err(())`.

## Risks

The main risk is representational drift. If new variants are added to lower-level ID enums or high-level wrapper enums, this file must be updated consistently. Exhaustive matches catch many such cases at compile time.

Fallible conversions use `()` as the error type, so callers receive no detailed explanation when conversion fails. This is simple but can obscure whether failure was due to builtin derive items or another unsupported wrapper.

Because conversions are broad and central, an incorrect mapping can affect many unrelated APIs. For example, a mismatched namespace conversion or generic definition mapping would propagate into diagnostics, display, and navigation.

## Test/Build Signals

There are no inline tests. Compile-time exhaustiveness is the strongest signal. Integration tests across HIR features exercise these conversions indirectly whenever IDs are wrapped, unwrapped, or converted through `TryFrom`.

Relevant behavior to validate includes builtin derive fallibility, field parent/local ID preservation, namespace conversion in `ItemInNs`, and expression store owner conversion for signature/body/variant-fields owners.
