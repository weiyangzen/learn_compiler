# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/multiple_dbs.rs

## Purpose
This compile-time integration test checks that multiple query-group traits can coexist and that one generated database trait can extend another.

## Important APIs/Data Structures
`DatabaseOne` declares an input and a tracked length query. `DatabaseTwo` extends `DatabaseOne` and declares a second tracked query. Free functions `length` and `second_length` are invoke targets typed against their respective trait objects.

## Control Flow
The file relies on integration-test compilation as the assertion. The macro expands both traits and must generate nonconflicting data structs, constructor functions, impls, setters, and shims.

## Dependencies
It depends on `query_group_macro::query_group` and `salsa::Database`.

## Integration Points
The test stresses supertrait integration across two macro-generated traits. `DatabaseTwo` must preserve the `DatabaseOne` bound so generated `second_length` code can call inherited input behavior through trait object methods.

## Risks
There are no runtime assertions, so it does not validate memoization or setter behavior. The two traits have distinct names; it does not cover generated-name collisions in the same module beyond normal macro outputs.

## Test/Build Signals
Successful compilation signals that generated impls and supertrait bounds remain valid when multiple query groups are present in one crate.
