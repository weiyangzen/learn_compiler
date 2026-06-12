# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/generics.rs

## Purpose
This file adapts rust-analyzer generic parameter metadata to the next solver's `GenericsOf` interface. It provides a `generics` lookup function for `SolverDefId` and a lightweight `Generics` wrapper.

## Important APIs and Data Structures
- `generics(interner, def)` resolves a `SolverDefId` into `Generics`.
- `Generics` wraps `crate::generics::Generics` and optionally appends one extra parameter.
- `from_generic_def` and `from_generic_def_plus_one` construct wrappers from rust-analyzer generic definitions.
- `iter_id` yields `GenericParamId`s for argument construction.
- The `GenericsOf` impl exposes `count` to rustc type IR.

## Control Flow
The lookup first attempts to convert the solver id to `GenericDefId`. Special cases handle interned opaque types by redirecting to their defining function or type alias, builtin derive impls by delegating to builtin derive generics, and anonymous consts by consulting the owning generic definition. For anonymous consts that cannot use generic params, it returns an empty generic set tied to the owner.

## Dependencies
The code depends on `hir_def::{GenericDefId, GenericParamId}`, the `HirDatabase`, local `SolverDefId` and `DbInterner`, builtin derive generic helpers, and rust-analyzer generic queries/defaults.

## Integration Points
`GenericArgs::for_item` and identity/error argument construction call `interner.generics_of`, which resolves through this file. Opaque type and anonymous const handling here directly affects substitution shape in solver queries.

## Risks
The function panics for ids that have no generics mapping, so every solver path that requests generics must pass an expected id kind. Anonymous const behavior depends on `allow_using_generic_params`; incorrect ownership metadata can either leak unavailable params or hide required params. Builtin derive extra parameters must stay synchronized with derive lowering.

## Test and Build Signals
Relevant tests include generic argument construction for normal items, opaques from return-position and type-alias `impl Trait`, builtin derive impls, and anonymous consts with and without generic parameter access.
