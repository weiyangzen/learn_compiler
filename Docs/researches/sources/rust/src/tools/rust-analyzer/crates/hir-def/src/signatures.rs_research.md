# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/signatures.rs

## Purpose

This file defines the lowered signature IR for hir-def items. It turns AST declarations into Salsa-tracked structs containing names, generic params, type refs, expression stores, ABI data, flags, fields, enum variants, and source maps used by later semantic analysis.

## Important APIs and data structures

Major tracked signature types include `StructSignature`, `UnionSignature`, `EnumSignature`, `ConstSignature`, `StaticSignature`, `ImplSignature`, `TraitSignature`, `FunctionSignature`, `TypeAliasSignature`, `VariantFields`, and `EnumVariants`. Flag bitsets include `StructFlags`, `EnumFlags`, `ConstFlags`, `StaticFlags`, `ImplFlags`, `TraitFlags`, `FnFlags`, and `TypeAliasFlags`. Field and body structures include `FieldData`, `FunctionBody`, `SimpleBody`, `VariantFieldsBody`, `InactiveEnumVariantCode`, and `extern_block_abi`.

## Control flow

Each signature query looks up the item location, obtains source syntax, reads attributes through `AttrFlags`, lowers generic params or type refs through `expr_store::lower`, sets compact flags from tokens and attributes, and returns an `Arc` plus `ExpressionStoreSourceMap` when needed. `VariantFields::with_source_map` dispatches by enum variant, struct, or union and calls `lower_field_list`. `lower_fields` cfg-filters fields, lowers types/default const args, records visibility and unsafe markers, and stores inactive-code diagnostics. `EnumVariants::of` cfg-filters variants and interns active variant IDs.

## Dependencies

The file depends on syntax AST traits, `hir_expand::InFile`, `la_arena`, `rustc_abi`, `cfg`, `thin_vec`, `triomphe::Arc`, attribute flags, item-tree visibility, expression-store lowering, generic params, type refs, and database lookup/interning infrastructure.

## Integration points

Signature queries feed type inference, trait solving, layout/ABI logic, method lookup, visibility checks, field lookup, enum variant path resolution, and diagnostics. `path_resolution.rs` uses `EnumVariants` to resolve `Enum::Variant`; `visibility.rs` uses `VariantFields` to resolve field visibility.

## Risks

Flags are memory-optimized summaries, so forgetting to set a bit can make downstream code skip needed attribute queries. Cfg-filtered fields and variants must keep arena indexes aligned with source maps. Default field values and const args are lowered into expression stores, so expression-store diagnostics can originate from signature lowering. Salsa tracked queries make accidental dependency broadening an incremental performance risk.

## Test/build signals

Signals include hir-def and hir-ty tests covering signatures, enum variants, fields, repr/ABI, unsafe/static/function flags, default fields, cfg-disabled fields/variants, and name resolution of enum variants. Within this subset, enum variant import tests and visibility field tests exercise this file indirectly.
