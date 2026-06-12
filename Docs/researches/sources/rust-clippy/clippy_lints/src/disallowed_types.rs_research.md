# Research: sources/rust-clippy/clippy_lints/src/disallowed_types.rs

## Purpose
Implements configurable `DISALLOWED_TYPES`, warning on use imports, type paths, primitive types, and trait references listed in `clippy.toml`.

## Important APIs/Data Structures
`DisallowedTypes` stores `def_ids: DefIdMap<...>` and `prim_tys: FxHashMap<PrimTy, ...>`. `def_kind_predicate` accepts structs, unions, enums, traits, type aliases, foreign types, and associated types.

## Control Flow
`new` builds maps with `create_disallowed_map(..., PathNS::Type, ..., include_primitives = true)`. `check_res_emit` normalizes `Res::Def` and `Res::PrimTy` lookups. Hooks examine single `use` items, HIR type paths, and poly trait refs, then emit the configured diagnostic amendment.

## Dependencies
Depends on Clippy config path resolution, rustc HIR type and use item APIs, primitive type resolution, and `DisallowedPath`.

## Integration Points
The pass is used wherever typed HIR exposes a type namespace resolution. It aligns with disallowed methods/fields/macros by using the same configuration object and amendment callback.

## Risks
Only single imports are checked in `check_item`; glob/group imports require different handling. Trait refs and primitive types need separate paths to avoid missing common type uses.

## Test/Build Signals
Tests should cover type annotations, generic bounds, trait refs, single imports, primitive types, reasons, replacements, invalid allow-invalid config, and nonmatching namespaces.
