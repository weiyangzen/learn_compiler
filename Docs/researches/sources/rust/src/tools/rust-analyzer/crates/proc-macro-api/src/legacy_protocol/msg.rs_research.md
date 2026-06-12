# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/legacy_protocol/msg.rs

## Purpose

Defines the newline-delimited JSON legacy RPC message schema shared by the rust-analyzer proc-macro client and the external proc-macro server. It also re-exports the flat token-tree representation used inside expansion requests and responses.

## Important APIs and Data Structures

Key types are `Request`, `Response`, `SpanMode`, `ServerConfig`, `ExpandMacro`, `ExpandMacroData`, `ExpandMacroExtended`, `ExpnGlobals`, `PanicMessage`, and the `Message` trait. `Request` covers API version checks, dylib macro discovery, macro expansion, and server configuration; `Response` mirrors those operations and adds the extended expansion response used when rust-analyzer span mode is enabled.

## Control Flow

The client serializes a `Request` through `Message::write`, which delegates to JSON encoding and newline framing. The server reads with `Request::read`, matches the variant, executes list/expand/config logic, and sends a `Response`; expansion payloads carry `FlatTree` values plus optional span tables and global span indices.

## Dependencies

Depends on `serde`, `serde_derive`, `paths::Utf8PathBuf`, the local JSON transport module, `ProcMacroKind`, and `legacy_protocol::msg::flat`. The tests depend on `tt`, `span`, and `intern` fixtures to verify token-tree round trips.

## Integration Points

This is the compatibility contract for `proc-macro-api::legacy_protocol`, `proc-macro-srv-cli::main_loop::run_old`, and clients that still use JSON framing. The bidirectional protocol intentionally keeps `ApiVersionCheck` first for postcard discriminant stability, so this schema also influences cross-protocol compatibility expectations.

## Risks

Variant order and field defaults are protocol-sensitive. Changing `ExpnGlobals` serialization, span table semantics, or `ExpandMacroExtended` can break older servers and clients. The JSON reader also ignores non-object stdout noise, so malformed macro debugging output can hide real protocol problems until a valid JSON line is expected.

## Test and Build Signals

Unit tests build representative `tt::TopSubtree` values and verify JSON round trips for supported protocol versions. With `sysroot-abi`, tests also round-trip through proc-macro `TokenStream`, covering literal kind/raw identifier/close-span evolution.
