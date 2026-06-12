# Research: sources/rust/compiler/rustc_middle/src/query/plumbing.rs

## Purpose

This file defines the shared query-system runtime structures and the macro callback that expands the query catalog into concrete APIs. It bridges `queries.rs` declarations to `TyCtxt` methods, provider tables, vtables, tagged keys, arenas, and ensure/feed accessors.

## Important APIs/data structures

- `QueryState<K>` tracks active keys for one query.
- `ActiveKeyStatus` distinguishes started and poisoned query evaluations.
- `Cycle` stores query stack frames for cycle diagnostics.
- `QueryMode` and `EnsureMode` distinguish normal and ensure execution.
- `QueryVTable<C>` stores per-query flags, cache, state, provider/executor function pointers, disk-cache hooks, hashing, cycle handling, formatting, and tagged-key creation.
- `QuerySystem` owns all query arenas, vtables, providers, side effects, optional `OnDiskCache`, job counter, and cycle-handler nesting.
- `TyCtxtAt`, `TyCtxtEnsureOk`, `TyCtxtEnsureResult`, and `TyCtxtEnsureDone` are query-call wrappers.
- `define_callbacks!` generates per-query modules, provider structs, vtable structs, tagged key enum, and methods.

## Control flow

Runtime callers enter through generated `TyCtxt` methods. Plain methods create a `TyCtxtAt` with `DUMMY_SP`; span-aware methods call `inner::query_get_at`; ensure methods call the corresponding `inner` helpers; feed methods call `query_feed`. The generated per-query module converts provider values to erased cache values, optionally allocating in arenas. `TaggedQueryKey` handles names, descriptions, and default spans for diagnostics.

## Dependencies

This module depends on dep-graph types, stable hashing, generated query items from `crate::queries`, cache/key traits, on-disk cache, spans, diagnostics, worker-local arenas, locks, and `TyCtxt`. Its macros are consumed by `queries.rs`.

## Integration points

`queries.rs` invokes `rustc_with_all_queries! { define_callbacks! }`. `query/inner.rs` consumes `QueryVTable` and wrappers. Provider registration fills generated `Providers` and `ExternProviders`. Incremental compilation uses vtable disk-cache and hash hooks. Cycle reporting uses `TaggedQueryKey` and `QueryStackFrame`.

## Risks

Macro changes have very large blast radius because every query accessor and provider table is generated here. Incorrect `ProvidedValue`/`Value` handling can break arena-cached queries. The key/value size compile-time checks protect performance assumptions and should be adjusted only deliberately. Ensure-mode semantics are subtle and tied to incremental green-node behavior.

## Test/build signals

A successful rustc build validates macro expansion across all queries. Query cycle diagnostics, incremental cache reuse, feedable queries, arena-cached queries, and ensure-mode behavior are important runtime signals. Any change here deserves broad compiler and incremental test coverage.
