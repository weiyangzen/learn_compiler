# Research: sources/rust/compiler/rustc_errors/src/lib.rs

## Purpose
This file is the root of `rustc_errors`. It re-exports the diagnostic API, defines shared diagnostic data types, owns `DiagCtxt` and `DiagCtxtHandle`, and implements the main diagnostic emission, counting, stashing, delayed-bug, and lint expectation lifecycle.

## Important APIs and data structures
Public exports include error codes, diagnostic traits/builders, emitter color config, diagnostic impl helpers, message/span argument types, `ErrorGuaranteed`, fatal-error helpers, and macros. `SuggestionStyle`, `Suggestions`, `CodeSuggestion`, `Substitution`, `SubstitutionPart`, and `TrimmedSubstitutionPart` model code fixes. `DiagCtxt` wraps a locked `DiagCtxtInner`; `DiagCtxtHandle` is the lightweight emission handle. `DiagCtxtInner` stores flags, error guarantees, lint error guarantees, delayed bugs, deduplicated counts, boxed emitter, tracking state, emitted diagnostic hashes/codes, stashed diagnostics, future-breakage diagnostics, fulfilled expectations, and optional ICE file. `StashKey`, `DiagCtxtFlags`, `Level`, `Style`, and `TerminalUrl` are shared enums used across the crate.

## Control flow
Session code creates a `DiagCtxt` with an emitter and obtains a handle. Public handle methods create structured diagnostics at levels such as bug, fatal, error, delayed bug, warning, note, help, allow, and expect. `Diag::emit` ultimately calls `DiagCtxtInner::emit_diagnostic`, which handles future-breakage collection, treat-error-as-bug promotion, delayed-bug buffering, warning suppression, allow/expect suppression, lint expectation fulfillment, diagnostic tracking, deduplication, once-only child notes, counting, emitter dispatch, and error-guarantee creation. Stashed diagnostics can be stolen, modified, replaced, or flushed later. `Drop` for `DiagCtxtInner` emits stashed diagnostics, flushes delayed bugs if necessary, and validates `must_produce_diag`. `print_error_count` emits final count summaries and `rustc --explain` hints.

## Dependencies
The root depends on `rustc_data_structures` for locks, hash/index sets, stable hashing, and atomic hook storage; `rustc_error_messages` for message, argument, and multispan types; `rustc_lint_defs` for lint levels and expectation IDs; `rustc_span` for spans and error/fatal guarantees; `rustc_hashes` for diagnostic hash keys; and local modules for emitters, formatting, diagnostic builders, and timings.

## Integration points
This is the primary API consumed by parser, expansion, lint, type checking, codegen, rustdoc, and external tools using rustc internals. Emitters plug in through `DynEmitter`. Incremental diagnostic replay hooks through `TRACK_DIAGNOSTIC`. Cargo-facing future-breakage and unused-extern reports leave through emitter extension methods. The stashing API coordinates parser and later semantic stages that can improve diagnostics before emission.

## Risks
The emission path has many invariants: error guarantees must only be created for diagnostics guaranteed to emit, stashed errors count before display, delayed bugs must flush only when no hard errors occur, and `treat_err_as_bug` must promote at the right count. Deduplication hashes intentionally omit some fields, so changes to `DiagInner::keys` affect duplicate behavior. `reset_err_count` destructures `DiagCtxtInner` to force updates when fields are added. Stashed diagnostics use `swap_remove` with a FIXME, so ordering/key semantics may be fragile. `flush_delayed` can write to an ICE file and then panic with a marker payload.

## Test/build signals
There are no local unit tests in this file. Signals come from the entire compiler test suite: UI diagnostics, lint expectation tests, delayed-bug ICE tests, JSON/cargo integration, and external-tool reuse. Static size assertions protect `PResult` layout, and compile-time exhaustiveness in destructuring catches some state additions.
