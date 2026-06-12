# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/lru.rs

## Purpose
This integration test verifies that the macro accepts `#[salsa::lru(...)]` and forwards it into generated tracked query attributes for both plain and invoked query names.

## Important APIs/Data Structures
`LruDB` declares an input and two LRU-tracked queries. `length_query` and `invoked_query` are invoked functions. `LoggerDb` captures event logs for the generated calls.

## Control Flow
Each test sets `input_string`, calls a generated query, checks the returned length, then asserts the expected Salsa execution sequence. The log must include creation/validation of generated input data and execution of the corresponding shim.

## Dependencies
The test depends on `expect-test`, `query_group_macro`, `LoggerDb`, and Salsa runtime/event behavior.

## Integration Points
It validates the macro parser's `lru` branch and the token emission path that adds `lru = 16` to `#[salsa_macros::tracked(...)]`.

## Risks
The test does not directly prove cache eviction semantics; it only proves the query compiles and executes with the LRU attribute present. Exact log IDs remain sensitive to Salsa internals.

## Test/Build Signals
Passing tests indicate that `#[salsa::lru(16)]` is parsed, emitted, and accepted by `salsa_macros::tracked` for the generated shim functions.
