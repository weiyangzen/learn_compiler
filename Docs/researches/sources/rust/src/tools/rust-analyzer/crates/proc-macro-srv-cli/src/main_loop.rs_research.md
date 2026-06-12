# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/src/main_loop.rs

## Purpose

Contains the protocol server loop for both legacy JSON and bidirectional postcard modes. It translates API messages into `proc_macro_srv` calls, converts flat token trees into server token streams, handles rust-analyzer span mode, and services bidirectional span subrequests.

## Important APIs and Data Structures

Important APIs and structures include `run`, `run_old`, `run_new`, `handle_expand`, `handle_expand_id`, `handle_expand_ra`, `ProcMacroClientHandle`, `SpanTrans`, `send_response`, and the `ProcMacroClientInterface` implementation for subrequests. It uses legacy message types for flat trees and span tables, and bidirectional message types for postcard framing.

## Control Flow

`run` dispatches by `ProtocolFormat`. Both loops create an `EnvSnapshot`, a `ProcMacroSrv`, track `SpanMode`, and handle version, list, config, and expansion requests. ID mode maps span globals to `SpanId`; rust-analyzer mode deserializes the span table, resolves globals, converts tokens with span joins, expands, then serializes the updated span table. Bidirectional rust-analyzer mode can pause expansion to send `SubRequest`s and await `SubResponse`s.

## Dependencies

Depends on `proc_macro_api` protocol modules and `CURRENT_API_VERSION`, `proc_macro_srv` server APIs, std IO, panic marker utilities, and span conversion types. The file is compiled only when `sysroot-abi` exposes the real server stack.

## Integration Points

This is the bridge between the wire protocol and the proc-macro execution engine. It is called by the CLI binary and directly by integration tests, and it coordinates source/span callbacks needed by rust-analyzer-aware proc macros.

## Risks

Subrequest failures are represented by panic markers inside proc-macro execution, so protocol bugs can surface as expansion panics. The legacy loop has no bidirectional callbacks in rust-analyzer span mode, so APIs requiring client data are unavailable there. Span table indices are trusted and can panic if malformed.

## Test and Build Signals

Covered by `legacy_json.rs` and `bidirectional_postcard.rs` integration tests for version checks, macro listing, invalid paths, config, panic propagation, missing macro errors, and basic request sequences.
