# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/builtin_derive.rs

## Purpose

This file models builtin derive implementations without expanding their generated code. It records which builtin derive trait and method are involved so later HIR/type layers can synthesize the corresponding impl behavior from lowered data.

## Important APIs/Data Structures

- `BuiltinDeriveImplTrait` enumerates supported builtin derive traits: `Copy`, `Clone`, `Default`, `Debug`, `Hash`, `Ord`, `PartialOrd`, `Eq`, `PartialEq`, `CoerceUnsized`, and `DispatchFromDyn`.
- `BuiltinDeriveImplMethod` enumerates synthesized methods such as `clone`, `default`, `fmt`, `hash`, `cmp`, `partial_cmp`, and `eq`.
- Macro-generated methods on `BuiltinDeriveImplTrait` include `name`, `get_id`, `get_method`, and `all_methods`.
- `BuiltinDeriveImplMethod::name` returns the interned symbol for a method.
- `derive_macro` maps a builtin trait to the lang item for its derive macro.
- `trait_method` resolves the actual trait method `FunctionId` for a builtin derive impl.
- `with_derive_traits` maps a `BuiltinDeriveExpander` to one or more builtin derive traits.
- `BuiltinDeriveImplLoc::source` maps a synthesized derive impl location back to the source `#[derive(...)]` range.

## Control Flow

The `declare_enum!` macro defines the trait and method enums plus simple lookup methods in one place. Most derives map one expander to one trait in `with_derive_traits`. `CoercePointee` is special and yields both `CoerceUnsized` and `DispatchFromDyn`.

When a method is needed, `BuiltinDeriveImplMethod::trait_method` loads the impl location, fetches crate lang items, resolves the trait id from `BuiltinDeriveImplTrait::get_id`, and finds the method by interned name in the trait item set. For source navigation, `BuiltinDeriveImplLoc::source` retrieves the ADT ast id and module, then asks the stored derive attribute id to find the specific derive range by index.

## Dependencies

This file depends on `hir_expand::builtin::BuiltinDeriveExpander`, interned symbols in `intern::sym`, `LangItems`, definition IDs such as `AdtId`, `BuiltinDeriveImplId`, `BuiltinDeriveImplLoc`, `FunctionId`, and `MacroId`, plus `tt::TextRange` for source mapping.

## Integration Points

- Lowering/name-resolution records builtin derive impl IDs and locations, then this module provides trait/method identity for downstream type checking.
- `derive_macro` ties builtin derive traits to lang item macro IDs such as `CopyDerive` and `CloneDerive`.
- `trait_method` integrates synthesized impls with normal trait item lookup.
- `BuiltinDeriveImplLoc::source` supports IDE navigation and diagnostics pointing at the derive attribute rather than generated code.

## Risks

- The macro-generated mapping must stay consistent with lang item field names and symbol names; a renamed trait or method requires updates here.
- `CoercePointee` intentionally expands to two traits, making it easy to miss one consumer path if future derives become multi-trait.
- `trait_method` returns `None` when lang items are missing, so downstream code must tolerate incomplete sysroot/lang-item environments.
- Source mapping depends on `derive_index` and derive attribute IDs remaining aligned with the original attribute list.

## Test/Build Signals

There are no local tests in this file. Build coverage comes from enum exhaustiveness and type checking against `BuiltinDeriveExpander` and lang item names. Behavioral validation is indirect through builtin derive lowering, type inference, and IDE source-navigation tests.
