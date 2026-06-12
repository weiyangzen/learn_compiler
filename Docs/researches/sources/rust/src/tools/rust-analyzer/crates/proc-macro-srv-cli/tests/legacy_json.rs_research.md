# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/tests/legacy_json.rs

## Purpose

Integration tests for the CLI main loop in legacy newline-delimited JSON mode.

## Important APIs and Data Structures

The test cases cover version checks, macro listing, invalid dylib paths, config changes, rust-analyzer span config acknowledgement, panic propagation, basic call flow, and missing macro expansion. They use legacy `Request`, `Response`, `ExpandMacro`, `ExpandMacroData`, `ExpnGlobals`, `ServerConfig`, and span table helpers.

## Control Flow

Each test starts the server with `ProtocolFormat::JsonLegacy`, sends one or more JSON-framed requests through `request_legacy`, and matches the response. Expansion tests perform an API version check, build an empty flat token tree, and call fixture macros by name.

## Dependencies

Depends on `expect-test`, `proc_macro_api::legacy_protocol::msg`, `CURRENT_API_VERSION`, and shared utilities from `tests/common/utils.rs`. It is gated by `sysroot-abi`.

## Integration Points

These tests validate the compatibility path used by clients that do not negotiate postcard mode. They also provide expected macro inventory for the `proc-macro-test` dylib.

## Risks

The tests do not exercise successful non-empty macro expansion in the CLI path, nor source/span callback behavior. They rely on exact error strings for missing macros and prefix matching for invalid dylib load errors.

## Test and Build Signals

Primary signal is `cargo test -p proc-macro-srv-cli --features sysroot-abi --test legacy_json`. Expected macro lists are stored as `expect-test` snapshots.
