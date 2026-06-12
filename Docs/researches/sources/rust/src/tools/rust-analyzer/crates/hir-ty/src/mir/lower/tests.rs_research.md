# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/lower/tests.rs

## Purpose

This file contains focused regression tests for MIR lowering and borrow checking over lowered MIR. The tests create fixture crates, locate functions and impl methods, and force `db.mir_body` or `db.borrowck` queries to run.

## Important APIs/Data Structures

- `lower_mir` loads a fixture and invokes `db.mir_body` for each top-level function in the final file.
- `check_borrowck` loads a fixture, collects top-level functions and impl-associated functions, and invokes `db.borrowck`.
- `TestDB::with_many_files`, `WithFixture`, `setup_tracing`, and `attach_db` provide the test harness.
- `DefWithBodyId` is used to normalize function and impl method bodies for borrow checking.

## Control Flow

Each helper builds a `TestDB`, attaches the database context, obtains the module for the last fixture file, reads its definition map scope, collects relevant function ids, and evaluates the target query. The query result is intentionally ignored; the test is checking that the query does not panic or regress into an unexpected internal failure.

`dyn_projection_with_auto_traits_regression_next_solver` forces MIR lowering for a closure cast involving a trait-object associated type with auto traits. `regression_21173_const_generic_impl_with_assoc_type` forces borrow checking for an impl with const generics and an associated type parameter.

## Dependencies

- Depends on HIR definition maps and module scopes to find fixture declarations.
- Depends on `db.mir_body` and `db.borrowck` query behavior.
- Uses minicore fixture support for required traits and lang items.
- The borrowck helper depends on impl item lookup through `impl_items`.

## Integration Points

- The first test connects next-solver projection behavior to MIR lowering of closure casts.
- The second test connects associated types, const generics, impl method bodies, MIR lowering, and borrow checking.
- Both helpers are intentionally query-level tests, so they validate integration rather than isolated functions.

## Risks

- Because results are ignored, these tests mainly catch panics, query errors that surface as panics, and severe regressions; they do not assert exact MIR or diagnostics.
- Scope collection is limited to the final fixture file's module scope.
- Missing minicore items can make failures look like MIR lowering failures.
- The test file is small and regression-specific, so it is not comprehensive coverage for all lowering behavior.

## Test/Build Signals

- Passing tests mean the targeted fixture queries complete without crashing.
- Tracing setup helps debug query/lowering failures when assertions fail elsewhere.
- These tests should be run alongside broader MIR interpreter and borrow-check suites for meaningful coverage.
