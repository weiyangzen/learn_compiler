# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/server_impl/token_id.rs

## Purpose

Implements the legacy proc-macro bridge `Server` backend using opaque numeric `SpanId`s instead of full rust-analyzer spans. This supports older clients and simpler protocol modes.

## Important APIs and Data Structures

Key types are `SpanId(pub u32)` and `SpanIdServer<'a>`. The server stores call/def/mixed site ids, optional callback, and currently unreported tracked env vars/paths while implementing bridge token-stream and span methods for `TokenStream<SpanId>`.

## Control Flow

Token-stream operations parse, clone, concatenate, stringify, and decompose streams with the call-site span id. Most source-aware span APIs return defaults: empty file/path/text, line/column 1, range 0..0, source as self, join/subspan as a non-None approximation, and resolved/start/end as call site.

## Dependencies

Depends on std collections/ranges, `intern::Symbol`, rustc proc-macro bridge server traits, local bridge types, and `literal_from_str`.

## Integration Points

Constructed through `ProcMacroSrvSpan for SpanId` in `lib.rs` and used by legacy ID span mode in both JSON and postcard expansion handlers.

## Risks

This backend intentionally loses real source span information. Macros that depend on source text, real paths, or precise ranges get placeholders, although join/subspan return values are chosen to avoid common unwrap panics.

## Test and Build Signals

Covered by expected-output tests that show numeric span ids and by CLI expansion error/list tests using ID mode.
