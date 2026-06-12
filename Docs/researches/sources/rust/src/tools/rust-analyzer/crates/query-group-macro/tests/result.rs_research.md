# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/result.rs

## Purpose
This integration test confirms that query methods returning `Result<T, E>` compile and run through the generated query-group machinery.

## Important APIs/Data Structures
`Error` is a cloneable, debuggable, comparable error type. `ResultDatabase` declares an input and two invoked queries returning `Result<usize, Error>`.

## Control Flow
The test sets `input_string`, calls both generated result-returning queries, checks `Ok(input.len())`, and asserts the recorded Salsa event sequence.

## Dependencies
It depends on `expect-test`, `LoggerDb`, `query_group_macro`, and Salsa runtime behavior.

## Integration Points
The file validates token generation around nontrivial return types and ensures `syn::ReturnType::Type` handling preserves the full `Result<usize, Error>` type in methods and setters.

## Risks
Only the success path is tested; it does not verify propagation of `Err` values or memoization of failures. Event ID assertions remain coupled to Salsa internals.

## Test/Build Signals
Passing tests show that generic return types are preserved across generated shims and that multiple result queries can coexist with separate tracked database keys.
