# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/incremental.rs

## Purpose
This file tests incremental recomputation behavior for hir-ty queries. It verifies that editing source text invalidates only the expected Salsa queries: whitespace edits inside a function should not rerun inference, edits to one body should not invalidate unrelated bodies, and adding items should invalidate crate-level impl or trait-solving caches only when necessary.

## Important APIs/Data Structures
- `TestDB` builds fixture-backed databases and exposes `set_file_text` for incremental edits.
- `SourceDatabase` provides file text mutation and file identity access.
- `InferenceResult::of` forces inference for a `DefWithBodyId`.
- `TraitImpls::for_crate` forces trait-impl collection.
- `visit_module` walks `ModuleDefId` values from a crate def map.
- `execute_assert_events` wraps a computation in `db.log_executed`, compares the executed query list with an `Expect`, and checks required query execution counts.
- `salsa::EventKind` is used to filter cancellation checks when displaying event logs.

## Control Flow
Each test constructs a fixture, forces one or more queries, mutates the file text, then forces the same workload again. The expected query log is asserted before and after the edit. Function-body tests collect function definitions from the module and call `InferenceResult::of`; crate-level item tests force `TraitImpls::for_crate`; the trait-solving test collects body-bearing definitions and forces inference for each. The common `execute_assert_events` helper performs the query logging and count assertions.

## Dependencies
- Depends on `base_db`, `hir_def`, `salsa`, `test_fixture`, `expect_test`, and hir-ty's `InferenceResult`, `TraitImpls`, and `TestDB`.
- Relies on def-map stability, item-tree reuse, body lowering, signature queries, trait environments, impl collection, and trait solving query names.
- The tests assume stable query debug names such as `InferenceResult::for_body_`, `TraitImpls::for_crate_`, and `trait_solve_shim`.

## Integration Points
The module is an integration test for the incremental query graph rather than for one type rule. It connects parsing, AST IDs, item trees, body/source maps, signatures, trait environments, impl caches, and inference. It is especially relevant to editor responsiveness because rust-analyzer continuously edits in-memory files and relies on Salsa to avoid recomputing unrelated type information.

## Risks
- Query log assertions are intentionally strict and can be noisy when query names or dependency edges change.
- Overly broad invalidation may pass functional tests but fail these performance-oriented tests.
- Under-invalidation can create stale type results; these tests catch only the modeled edit patterns.
- The trait-solving invalidation test has a FIXME about next-solver fast paths, so future solver changes may require reinterpreting the expected query counts.

## Test/Build Signals
The file contains 7 `#[test]` cases. Passing it signals that key hir-ty incremental invalidation paths remain bounded for whitespace edits, body edits, added structs/enums/uses/impls, and trait-solve cache scenarios.
