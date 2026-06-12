# Research: sources/rust/compiler/rustc_middle/src/ty/context/tls.rs

## Purpose
This file manages the thread-local implicit compiler context. It lets code recover the current `TyCtxt`, current query job, query depth, and dependency-tracking task from TLS while a `GlobalCtxt::enter` or query execution is active.

## Important APIs/Data Structures
- `ImplicitCtxt<'a, 'tcx>` stores `tcx`, optional `query`, `query_depth`, and `task_deps`.
- `ImplicitCtxt::new` creates the base context for a `GlobalCtxt`.
- `enter_context` installs an `ImplicitCtxt` for the duration of a closure and restores the old pointer afterward.
- `with_context_opt`, `with_context`, `with`, and `with_opt` provide optional or panicking access to the current context or `TyCtxt`.
- `erase` and `downcast` convert between typed references and the untyped pointer stored in the Rayon-preserved TLV.

## Control Flow
`enter_context` replaces the current TLV pointer with the erased implicit context pointer, installs a deferred reset, and executes the caller's closure. Accessors read the TLV pointer; null means no context, non-null is downcast back to `ImplicitCtxt`. The panicking variants require a context, while the optional variants pass `None` when outside compiler context.

## Dependencies
The file depends on `rustc_thread_pool::tlv::TLV` so the value is preserved across Rayon jobs. It also uses `rustc_data_structures::sync` to assert cross-thread safety, `TaskDepsRef` for dependency tracking, and `QueryJobId` for current-query identity.

## Integration Points
`GlobalCtxt::enter` in `context.rs` creates and installs this context. Diagnostic formatting in `valtree.rs`, `diagnostics.rs`, `error.rs`, and stable hashing in `impls_ty.rs` call `ty::tls::with` or `with_opt` to access `TyCtxt` without an explicit parameter.

## Risks
The downcast is unsafe and relies on the closure-scoped lifetime discipline enforced by `enter_context`. Calling panicking accessors outside compiler context will ICE. Cross-thread access is intentionally supported for Rayon-preserved TLV but requires `ImplicitCtxt` to remain sync-safe. Incorrect restoration would leak query/dependency state across compiler operations.

## Test/Build Signals
Signals include query execution tests, parallel rustc tests, diagnostic formatting that requires implicit `TyCtxt`, and stable hashing of allocation IDs. Failures often appear as "no ImplicitCtxt stored in tls" panics or incorrect dependency tracking.
