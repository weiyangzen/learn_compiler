# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/transport/json.rs

## Purpose

Implements newline-delimited JSON framing and serde conversion for the legacy proc-macro protocol.

## Important APIs and Data Structures

Important functions are `read`, `write`, `encode`, and `decode`. The buffer type is `String`; `read` returns `None` for EOF/empty data and skips non-JSON lines that macros may print to stdout.

## Control Flow

`write` serializes a message string, appends a newline, and flushes. `read` repeatedly reads a line, strips the trailing newline, ignores lines that do not start with `{`, and returns the next likely JSON object for serde decoding. `decode` disables serde_json's recursion limit to support very deep token trees.

## Dependencies

Depends on `std::io`, `serde::Serialize`, `serde::de::DeserializeOwned`, and `serde_json`. It is used by `legacy_protocol::msg::Message` implementations.

## Integration Points

This file provides the actual wire framing for `Request` and `Response` in legacy mode, including tolerance for procedural macros that incorrectly print debugging output to stdout.

## Risks

Line-based framing assumes one JSON object per line. `buf.pop()` is called after every read and therefore expects newline-terminated protocol data; unusual EOF without newline can lose one byte. Skipping non-object output is pragmatic but may obscure noisy macro behavior.

## Test and Build Signals

Coverage is indirect through legacy JSON CLI integration tests and token-tree round-trip unit tests. Failures usually appear as serde decode errors, EOF, or missing-response server errors.
