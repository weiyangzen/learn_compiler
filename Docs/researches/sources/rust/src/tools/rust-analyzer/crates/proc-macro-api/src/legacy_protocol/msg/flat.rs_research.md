# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/legacy_protocol/msg/flat.rs

## Purpose

Provides a serialization-friendly flat representation of rust-analyzer token trees and, with `sysroot-abi`, proc-macro server token streams. Its main job is to avoid deeply recursive JSON while preserving spans, delimiters, literals, punctuation, identifiers, and shared text.

## Important APIs and Data Structures

Important structures include `FlatTree`, `SpanDataIndexMap`, `SubtreeRepr`, `LiteralRepr`, `PunctRepr`, `IdentRepr`, `SpanTransformer`, `Writer`, and `Reader`. Public helpers serialize and deserialize span tables as packed `u32` chunks; `FlatTree` exposes conversions from/to `tt::SubtreeView`, resolved `tt::TopSubtree`, raw token streams, and span-resolved token streams.

## Control Flow

Writers breadth-first enqueue subtrees or groups, intern repeated strings, record span ids through a `SpanTransformer`, and encode child references as `index << 2 | tag`. Readers reconstruct nested subtrees or token streams in reverse subtree order so children exist before parents. Version checks switch between old and new layouts for close spans, literal kind/suffix, and raw identifiers.

## Dependencies

Depends on `tt`, `span`, `intern::Symbol`, `indexmap`, `rustc_hash`, serde derives, and protocol version constants. The proc-macro token-stream conversions are compiled only with `sysroot-abi` and depend on `proc_macro_srv` bridge types.

## Integration Points

This file is used by legacy JSON messages, bidirectional messages that reuse flat payloads, `proc-macro-srv-cli` expansion handlers, and client-side `ProcMacro::expand`. It is the bridge between rust-analyzer's `tt` model and the server's proc-macro ABI token model.

## Risks

The format is compact but brittle: chunk widths, tag bits, text indices, and version gates must remain synchronized across client and server. Invalid or mismatched span table indices can panic or silently fall back to the first span. Unsafe reconstruction of `SyntaxContext` assumes only trusted server data crosses the boundary.

## Test and Build Signals

Round-trip tests in `msg.rs` exercise `FlatTree::from_subtree` and `to_subtree_resolved` across protocol versions, and `sysroot-abi` tests cover conversion through proc-macro `TokenStream`. Integration tests in proc-macro-srv and proc-macro-srv-cli further validate literal, raw ident, delimiter, and span behavior.
