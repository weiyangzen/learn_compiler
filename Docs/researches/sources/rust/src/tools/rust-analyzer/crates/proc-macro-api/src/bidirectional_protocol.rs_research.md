# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/bidirectional_protocol.rs

## Purpose
Implements the newer postcard-based bidirectional proc-macro protocol, including subrequest handling during macro expansion.

## Important APIs/Data Structures
`run_conversation`, `SubCallback`, `version_check`, `enable_rust_analyzer_spans`, `find_proc_macros`, `expand`, and `reject_subrequests`.

## Control Flow
`run_conversation` writes the initial request, then loops reading messages. Final `Response` returns, `SubRequest` invokes a callback under `catch_unwind` and writes a `SubResponse`, and unexpected messages become `ServerError`s.

## Dependencies
Depends on `paths::AbsPath`, `span::Span`, proc-macro API types, legacy `FlatTree`/span serialization helpers, `ProcMacroServerProcess`, and postcard transport.

## Integration Points
Used by `ProcMacroServerProcess` clients when the server supports bidirectional communication. Expansion converts token trees to flat wire trees, includes global span data, and resolves returned trees back to `tt::TopSubtree`.

## Risks
Protocol compatibility, callback panic handling, span table serialization, old-server fixups, and stream EOF/error wrapping are high-risk. Subrequests must not deadlock the caller/server conversation.

## Test/Build Signals
Test/build signals come from proc-macro expansion integration tests and version negotiation against proc-macro-srv; mismatches produce `unexpected response`, decode, or expansion errors.
