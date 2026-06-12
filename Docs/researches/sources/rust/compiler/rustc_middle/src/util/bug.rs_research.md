# Research: sources/rust/compiler/rustc_middle/src/util/bug.rs

## Purpose
This file backs the `bug!` and `span_bug!` macros with compact, cold formatting functions. It also provides a query hook for deliberately triggering delayed bugs from inside the query system.

## Important APIs/data structures
`bug_fmt` formats a non-span compiler bug. `span_bug_fmt` formats a span-attached compiler bug. Both delegate to `opt_span_bug_fmt`, which includes the caller `Location` in the message. `trigger_delayed_bug` emits a delayed bug at a definition span. `provide` installs `trigger_delayed_bug` into query providers.

## Control flow
The macro wrappers are `#[cold]`, `#[inline(never)]`, and `#[track_caller]` to keep normal callsites small while preserving caller location. `opt_span_bug_fmt` calls `tls::with_opt` to determine whether a `TyCtxt` is available. With a context, it routes to the diagnostic context's `span_bug` or `bug`; without one, it panics with `panic_any`.

## Dependencies
The file depends on `rustc_errors::MultiSpan`, `rustc_span::Span`, panic location APIs, `TyCtxt`, and thread-local type context access through `ty::tls`.

## Integration points
Compiler-internal assertions throughout rustc_middle and dependent crates use the macros that call these functions. The delayed-bug query supports tests of diagnostics, query execution, and incremental compilation behavior when delayed bugs are emitted inside queries.

## Risks
Bug formatting must avoid expensive normal-path codegen and must behave sensibly without a `TyCtxt`, such as during early compiler initialization or non-query contexts. The delayed-bug query is intentionally test-oriented and should not be used as a general diagnostic mechanism.

## Test/build signals
Signals include UI tests that expect ICE-style bug reports, span bug formatting, delayed bug behavior, query-system delayed-bug tests, and compile-time or binary-size sensitivity around bug macro callsites.
