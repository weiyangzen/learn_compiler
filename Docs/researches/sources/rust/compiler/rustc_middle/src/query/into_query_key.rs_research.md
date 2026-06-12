# Research: sources/rust/compiler/rustc_middle/src/query/into_query_key.rs

## Purpose

This file defines explicit, cheap conversions accepted by query APIs. It lets generated and handwritten APIs accept narrower ID types where a query key is `DefId` or `LocalDefId` without using the broader `Into` trait.

## Important APIs/data structures

- `IntoQueryKey<K>` has one method, `into_query_key`.
- A blanket identity implementation converts any `K` to itself.
- Implementations convert `OwnerId`, `LocalDefId`, `ModDefId`, and `LocalModDefId` into the relevant `DefId` or `LocalDefId`.

## Control flow

Generated query methods use `maybe_into_query_key!` to accept `impl IntoQueryKey<DefId>` or `impl IntoQueryKey<LocalDefId>` for common ID keys. Before cache lookup or execution, they call `IntoQueryKey::into_query_key` to normalize the argument to the actual key type.

## Dependencies

The module depends on HIR owner and definition ID types: `OwnerId`, `DefId`, `LocalDefId`, `LocalModDefId`, and `ModDefId`.

## Integration points

`query/plumbing.rs` imports and uses the trait in generated `TyCtxt` methods. `query/mod.rs` re-exports it. `TyCtxt::typeck` and `TyCtxtEnsureOk::typeck` also use it for ergonomic local-definition inputs.

## Risks

This trait is intended only for trivial conversions. Adding expensive or semantically lossy conversions would hide work at query call sites and make key meaning less clear. Missing conversions reduce ergonomics but are usually compile-time failures.

## Test/build signals

Type checking of generated query methods and callers is the primary signal. Calls that pass `OwnerId` or local IDs to `DefId` queries should compile only when a deliberate `IntoQueryKey` impl exists.
