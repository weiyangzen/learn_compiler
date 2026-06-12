# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/bidirectional_protocol/msg.rs

## Purpose
Defines serializable wire messages for the bidirectional proc-macro protocol.

## Important APIs/Data Structures
`SubRequest`, `SubResponse`, `ParentSpan`, `BidirectionalMessage`, `Request`, `Response`, `ExpandMacro`, `ExpandMacroExtended`, `ExpandMacroData`, and `ExpnGlobals`; implements legacy `Message` using postcard encoding.

## Control Flow
Requests and responses are enum-tagged serde values. `Message::read` decodes length-framed postcard bytes from a buffered reader; `write` encodes and writes them through postcard transport.

## Dependencies
Depends on serde, `paths::Utf8PathBuf`, legacy `FlatTree`, `PanicMessage`, `ServerConfig`, `Message`, and `ProcMacroKind`.

## Integration Points
Shared by client protocol code and compatible server code to list macros, expand macros, negotiate API version/config, and answer server span/file subrequests.

## Risks
Wire-format changes require server/client version coordination. Range and span indices must be interpreted consistently by callback providers and the proc-macro server.

## Test/Build Signals
Validated by compile-time serde bounds plus proc-macro protocol integration tests; failures typically show as postcard decode errors, unexpected variants, or span-resolution regressions.
