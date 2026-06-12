# Research: sources/rust/compiler/rustc_expand/src/proc_macro.rs

## Purpose

This file adapts procedural macro clients to rustc's expansion interfaces. It runs bang, attribute, and derive proc macros through the proc-macro bridge, records profiling information, converts panics into diagnostics, parses derive output into annotatable items, and optionally caches derive output through a query during incremental compilation.

## Important APIs and data structures

- `exec_strategy(sess)` selects same-thread or cross-thread bridge execution based on session options.
- `record_expand_proc_macro` creates profiling guards with expansion span metadata.
- `BangProcMacro`, `AttrProcMacro`, and `DeriveProcMacro` wrap proc-macro bridge clients.
- `provide_derive_macro_expansion` provides the query body for cached derive expansion.
- `expand_derive_macro` runs a derive client and reports derive panics.
- `QueryDeriveExpandCtx` stores an erased `ExtCtxt` pointer plus derive client in scoped TLS for query execution.

## Control flow

Bang and attribute expansion both create a profiler guard, capture proc-macro backtrace settings, build a `proc_macro_server::Rustc` server from the current expansion context, and call `client.run`. Bridge errors are converted into `ProcMacroPanicked` or `CustomAttributePanicked` diagnostics with optional panic messages.

Derive expansion first tokenizes the annotated item and records whether it came from a statement context. If incremental caching and proc-macro caching are enabled, it enters `QueryDeriveExpandCtx` and asks `tcx.derive_macro_expansion`; otherwise it calls `expand_derive_macro` directly. The resulting token stream is parsed item-by-item, with statement items rewrapped as statements. If parsing emits errors, an additional `ProcMacroDeriveTokens` diagnostic is emitted.

The query provider invalidates on the defining proc-macro crate hash, then retrieves the current expansion context and client from scoped TLS before running the macro and arena-allocating the output token stream.

## Dependencies

The file depends on `rustc_proc_macro` bridge client/server types, `proc_macro_server::Rustc`, expansion traits and types from `crate::base`, `rustc_middle::ty::TyCtxt` for the derive query, `rustc_parse::parser::Parser`, session options for execution strategy, profiling helpers, and proc-macro diagnostics from `crate::errors`.

## Integration points

`BangProcMacro` implements `base::BangProcMacro`, `AttrProcMacro` implements `base::AttrProcMacro`, and `DeriveProcMacro` implements `MultiItemModifier`. The derive query is registered through `provide_derive_macro_expansion`. Output tokens from proc macros rejoin the normal parse/expand pipeline as `TokenStream`s or `Annotatable` items.

## Risks

Proc macros execute user code, so all bridge failures must be contained as diagnostics. Derive query caching uses a raw erased `ExtCtxt` pointer inside scoped TLS; safety depends on `QueryDeriveExpandCtx::with` only running during `enter`. The query key includes `LocalExpnId` and input tokens, and invalidation explicitly touches the defining crate hash; missing dependencies could cause stale cached proc-macro output. Derive output parsing must respect statement-item restrictions, especially for derives on local items inside functions.

## Test/build signals

Tests should cover bang, attr, and derive macro panics with and without panic messages; cross-thread execution strategy; derive output parsing failures; derives on statement items; incremental cached derive expansion invalidation when the proc-macro crate changes; and proc-macro backtrace/profile metadata. Build signals include trait signature changes in `base` and query signature changes in `TyCtxt`.
