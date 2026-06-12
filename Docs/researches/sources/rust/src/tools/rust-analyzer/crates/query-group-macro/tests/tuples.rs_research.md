# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/tuples.rs

## Purpose
This integration test verifies that tuple return types are preserved by generated query methods and tracked shims.

## Important APIs/Data Structures
`HelloWorldDatabase` declares an input and a query returning `(usize, usize)`. `LoggerDb` captures Salsa event traces.

## Control Flow
The test sets `input_string`, calls the generated `length_query`, asserts the tuple `(13, 13)`, and checks the expected Salsa events.

## Dependencies
It depends on `query_group_macro`, `LoggerDb`, `expect-test`, and Salsa runtime/event behavior.

## Integration Points
The file exercises macro return-type handling for tuple syntax and confirms the generated shim's return type exactly matches the trait signature.

## Risks
Only a simple tuple of copyable integers is tested; lifetimes, references, and nested tuple/generic combinations are not covered. Event logs are coupled to generated key naming and Salsa internals.

## Test/Build Signals
Passing tests show tuple returns compile and execute through generated input data and tracked shims.
