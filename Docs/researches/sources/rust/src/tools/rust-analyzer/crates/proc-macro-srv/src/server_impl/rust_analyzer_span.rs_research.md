# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/server_impl/rust_analyzer_span.rs

## Purpose

Implements the proc-macro bridge `Server` backend using rust-analyzer's full `span::Span` representation, enabling macros to query source text, paths, line/column data, parent/source spans, and accurate span transformations when callbacks are available.

## Important APIs and Data Structures

The central type is `RaSpanServer<'a>`, storing call/def/mixed sites, optional `ProcMacroClientHandle`, and currently unreported tracked env vars/paths. It implements all bridge server token-stream, symbol, literal, diagnostic, and span methods for `TokenStream<Span>`.

## Control Flow

Token-stream methods clone, concatenate, stringify, parse, and decompose local token streams. Span methods either delegate to the callback (`file`, `local_file`, `source_text`, `line_column`, `byte_range`, `span_source`, `span_parent`) or compute local transformations (`join`, `subspan`, `resolved_at`, `start`, `end`). Fixup AST ids are protected from range mutation.

## Dependencies

Depends on `rustc_proc_macro::bridge::server`, `span::{Span, TextRange, TextSize, FIXUP_ERASED_FILE_AST_ID_MARKER}`, `intern::Symbol`, local bridge types, `literal_from_str`, and the callback trait from `lib.rs`.

## Integration Points

Constructed through `ProcMacroSrvSpan for Span` in `lib.rs` and used when the client/server negotiate rust-analyzer span support. Bidirectional CLI mode supplies callbacks for source-related proc_macro APIs.

## Risks

Several APIs are still approximations: diagnostics are ignored, eager expression expansion returns the input, quote span save/recover is stubbed, and identifier normalization is not implemented. Incorrect callback responses can produce bad spans or panics.

## Test and Build Signals

Covered by server tests for span join, span operations, and line/column callback behavior, plus CLI rust-analyzer span mode configuration tests.
