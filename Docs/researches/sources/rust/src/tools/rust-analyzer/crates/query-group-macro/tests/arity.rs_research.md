# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/arity.rs

## Purpose
This integration test verifies that `#[query_group]` supports tracked queries with zero, one, two, and three explicit query parameters.

## Important APIs/Data Structures
The file defines the `ArityDb` trait with four `#[salsa::invoke_interned(...)]` methods. The invoked functions return `String` and accept `&dyn ArityDb` plus the corresponding query parameters.

## Control Flow
The test has no `#[test]` functions; compilation is the assertion. The macro must generate methods and shims with correctly forwarded argument lists for all declared arities.

## Dependencies
It depends on `query_group_macro::query_group` and the downstream `salsa::Database` trait. It relies on Rust's integration-test build to instantiate the macro expansion.

## Integration Points
The generated trait implementation must compile for a Salsa database implementor and correctly bind invoked free functions named `one`, `two`, `three`, and `none`.

## Risks
This is a compile-only test, so it catches arity expansion errors but not runtime memoization behavior. It uses only unit parameters and `String` returns, so it does not stress ownership or lifetimes.

## Test/Build Signals
A successful integration-test compile proves the macro can emit valid signatures for the covered arities. Any argument forwarding regression should produce a compiler error in this file.
