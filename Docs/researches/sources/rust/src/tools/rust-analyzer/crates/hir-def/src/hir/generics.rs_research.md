# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/hir/generics.rs

## Purpose

`generics.rs` defines pre-type HIR data for generic parameters and where predicates, and provides database accessors that retrieve generic params together with the expression store/source map owned by each generic definition.

## Important APIs and Data Structures

- Local ID aliases: `LocalTypeOrConstParamId` and `LocalLifetimeParamId`.
- Parameter data: `TypeParamData`, `LifetimeParamData`, `ConstParamData`, `TypeParamProvenance`, `TypeOrConstParamData`, `GenericParamData`, and `GenericParamDataRef`.
- `GenericParams` stores arenas for type/const params, lifetime params, and boxed `WherePredicate`s.
- `WherePredicate` variants model type bounds, lifetime outlives bounds, and higher-ranked `for` lifetime bounds.
- Accessors include `empty`, `of`, `with_store`, `with_source_map`, length checks, iterators, `find_type_by_name`, `find_const_by_name`, `trait_self_param`, and `find_lifetime_by_name`.

## Control Flow

Most methods are direct data accessors. `with_store` and `with_source_map` match on `GenericDefId` and retrieve the corresponding signature query result for enums, structs, unions, consts, functions, impls, statics, traits, and type aliases. Const and static definitions use the shared empty generic params but still return their signature expression store. Name lookup methods scan arenas and wrap local IDs with the parent `GenericDefId`.

## Dependencies

The file depends on `hir_expand::Name`, `la_arena`, `thin_vec`, signature query types, `DefDatabase`, top-level generic ID wrappers, `ExpressionStore`, `ExpressionStoreSourceMap`, and type/lifetime/const reference IDs.

## Integration Points

Signature lowering populates `GenericParams`; type inference, path resolution, and pretty-printing consume them. `scope.rs` uses `GenericParams::with_store` to compute scopes for signature expression roots. `pretty.rs` uses `GenericParams::of` and the iterators to render params, defaults, and where clauses.

## Risks

The trait self parameter is assumed to occupy local type/const param ID zero when present. `TypeParamData::name` can be `None` for impl Trait, so callers must not assume all type params have names. Returning `EMPTY` for const/static generic params is intentional, but their expression stores are still meaningful. Adding a new `GenericDefId` variant requires updating both store accessor matches.

## Test/Build Signals

Signals include signature expect tests for generic params, defaults, where clauses, impl Trait provenance, higher-ranked bounds, and const generics. Build signals include exhaustive `GenericDefId` matches and arena-index type correctness.
