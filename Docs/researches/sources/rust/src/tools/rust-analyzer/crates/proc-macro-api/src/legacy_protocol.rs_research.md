# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/legacy_protocol.rs

## Purpose
Implements the initial proc-macro server protocol retained for compatibility, while newer bidirectional support lives separately.

## Important APIs/Data Structures
`SpanId`, `version_check`, `enable_rust_analyzer_spans`, `find_proc_macros`, `expand`, and private request helpers `send_task`/`send_request`.

## Control Flow
Each public operation builds a legacy `Request`, sends it through `ProcMacroServerProcess::send_task_legacy`, then pattern-matches the expected `Response`. Expansion serializes token trees/spans to `FlatTree`, sends `ExpandMacro`, then resolves returned flat trees.

## Dependencies
Depends on legacy message types, `paths::AbsPath`, `span::Span`, `ProcMacro`, `ProcMacroServerProcess`, protocol version constants, and span serialization helpers.

## Integration Points
Used for older proc-macro-srv communication and compatibility consumers. It shares `SpanMode` and flat-tree conversion machinery with the bidirectional path.

## Risks
Legacy wire compatibility constrains data layout. Global span serialization is gated by protocol version, and fixup behavior must preserve compatibility with older servers.

## Test/Build Signals
Validated by proc-macro API/server integration and version negotiation tests; errors appear as failed request IO, unexpected response variants, or incorrect expanded token trees.
