# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/old_and_new.rs

## Purpose
This integration test verifies compatibility between the query-group migration macro and new Salsa input/tracked functions. It covers queries that take a new-style `#[salsa_macros::input]` value directly.

## Important APIs/Data Structures
`Input` is a new Salsa input struct with a `str` field. `PartialMigrationDatabase` declares unadorned, invoked, and invoked-tracked query methods. `invoke_length_tracked_actual` is itself a `#[salsa_macros::tracked]` function.

## Control Flow
Tests create an `Input` value with `Input::new`, call generated query methods on `LoggerDb`, assert returned string length, and compare Salsa event logs. The final baseline test defines and calls a new-style tracked function directly for comparison.

## Dependencies
The file depends on `expect-test`, `query_group_macro`, `salsa-macros`, `LoggerDb`, and Salsa's new input/tracked APIs.

## Integration Points
This test is an important migration bridge: it confirms macro-generated shims can operate over user-supplied new Salsa input structs rather than only generated `<Trait>Data` inputs. It also checks nested tracked calls when an invoked target is already tracked.

## Risks
The `invoke_tracked_query` test includes a TODO questioning whether the shape makes sense, so it documents an uncertain compatibility behavior. Exact event logs are fragile across Salsa changes.

## Test/Build Signals
Passing tests show the macro supports partial migration scenarios and that generated shims produce comparable event traces to direct new Salsa tracked functions.
