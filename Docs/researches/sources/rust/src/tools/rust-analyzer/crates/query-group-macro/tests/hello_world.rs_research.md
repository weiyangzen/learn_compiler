# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/hello_world.rs

## Purpose
This integration test exercises the core query-group macro behavior: inputs, invoked interned queries, unadorned tracked queries, renamed invoke targets, transparent queries, and transparent invoked queries.

## Important APIs/Data Structures
`HelloWorldDatabase` declares one input query and several query shapes. `LoggerDb` is imported from the test helper to record Salsa events. The invoked functions compute the length of the input string through the generated database trait.

## Control Flow
Each test creates a `LoggerDb`, sets the generated `input_string` input, calls one generated query, checks the returned length, and asserts an exact event log with `expect-test`. Transparent queries are expected to avoid an extra tracked shim execution, while tracked queries are expected to execute `<query>_shim`.

## Dependencies
The test depends on `expect-test`, `query_group_macro`, `salsa`, `salsa-macros` through `LoggerDb`, and generated setter methods from the macro.

## Integration Points
This file is a behavioral integration point between the macro expansion and Salsa's event model. It validates that generated input data construction, memo validation, and tracked query shims line up with expected Salsa database keys.

## Risks
The asserted log strings include generated database key IDs, making the test sensitive to Salsa internals and macro-generated query ordering. The transparent invoked case expects a tracked shim despite the transparent attribute, documenting a nuanced interaction that could surprise maintainers.

## Test/Build Signals
Passing tests show both compilation and runtime behavior across the main macro modes. Failures typically indicate changed Salsa event ordering, generated identifier changes, or incorrect query-kind classification.
