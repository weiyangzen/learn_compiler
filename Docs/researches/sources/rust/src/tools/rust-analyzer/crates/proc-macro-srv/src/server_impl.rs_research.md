# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/server_impl.rs

## Purpose

Defines the server backend module boundary and literal parsing helper used by both span backend implementations.

## Important APIs and Data Structures

Exports submodules `rust_analyzer_span` and `token_id`. The main function is `literal_from_str<Span>`, which tokenizes a string and constructs a proc-macro bridge literal for the supplied span.

## Control Flow

`literal_from_str` tokenizes with rustc_lexer, accepts either a literal or a leading minus followed by an int/float literal, rejects extra tokens, extracts literal kind and suffix start, and delegates to `token_stream::literal_from_lexer`.

## Dependencies

Depends on `rustc_lexer` or `ra_ap_rustc_lexer` through crate aliasing, plus local bridge and token_stream helpers.

## Integration Points

Both `SpanIdServer` and `RaSpanServer` call this helper to implement proc_macro's `Literal::from_str` behavior consistently across span modes.

## Risks

The helper supports only single literal strings and special-cases negative numeric literals. Lexer behavior changes can affect literal parsing and therefore macro output compatibility.

## Test and Build Signals

Covered by expansion tests that clone and synthesize many literal forms, including negative integer and float literals.
