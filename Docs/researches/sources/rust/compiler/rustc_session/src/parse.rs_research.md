# Research: sources/rust/compiler/rustc_session/src/parse.rs

## Purpose
This file defines `ParseSess`, the parser-session state that outlives individual parser instances. It owns diagnostics, source-map access, buffered lints, feature-gate spans, symbol occurrence tracking, raw/bad identifier bookkeeping, and attribute-id generation for parsing.

## Important APIs/Data Structures
`GatedSpans` stores `FxHashMap<Symbol, Vec<Span>>` behind a `Lock` and supports `gate`, `ungate_last`, and `merge`. `SymbolGallery` stores the first span for each seen `Symbol` in an `FxIndexMap`. `ParseSess` contains a `DiagCtxt`, `Edition`, `SourceMap`, buffered early lints, ambiguous block-expression spans, `GatedSpans`, `SymbolGallery`, and an `AttrIdGenerator`.

Important methods include `new` for tests, `with_dcx` for normal construction, `emitter_with_note`, `source_map`, `clone_source_map`, `buffer_lint`, `dyn_buffer_lint`, `dyn_buffer_lint_sess`, `opt_span_buffer_lint`, and `dcx`.

## Control Flow
Construction creates or receives a `DiagCtxt` plus shared `SourceMap`, initializes edition from the root expansion data, and sets all parser accumulators to empty. Parser code records feature-gate spans through `GatedSpans::gate`, buffers lints into `buffered_lints`, and stores symbol/identifier metadata as parsing proceeds. Dynamic lint callbacks are wrapped into `DecorateDiagCompat`; session-aware callbacks downcast the erased session object back to `Session`.

## Dependencies
This file depends on `rustc_ast` attribute/node identifiers, `rustc_data_structures` locks and collections, `rustc_errors` diagnostics and emitters, `rustc_span` editions/hygiene/source maps/spans/symbols, and `crate::lint::{Lint, LintId}` plus `crate::Session` for session-aware lint callbacks.

## Integration Points
`Session` embeds a `ParseSess` and delegates `dcx()` and `source_map()` to it. Parser and AST lowering stages consume this state to report errors, defer lints until lint levels are known, check gated features later, and preserve span/source information.

## Risks
`ungate_last` assumes the provided span is the most recent span for the feature and will panic on an empty stack; it is intentionally discouraged. `merge` drains and replaces the gated-span map, so callers must understand ordering semantics. `dyn_buffer_lint_sess` relies on downcasting to `Session`; using it with another session payload would panic.

## Test/Build Signals
`ParseSess::new` is explicitly for tests, but this file has no local tests. Signals come from parser tests, feature-gate diagnostics, lint buffering behavior, and any diagnostics tests that exercise source-map-backed output.
