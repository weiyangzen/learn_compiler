# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower/path/tests.rs

## Purpose

This file tests selected behavior of path lowering and HIR-to-AST path segment recovery. It is focused on `lower/path.rs`, especially the synchronization between `lower_path` and `hir_segment_to_ast_segment`, plus a small check for parenthesized `Fn`-style path arguments.

## Important APIs/Data Structures

- Local helper `lower_path(path) -> (TestDB, ExpressionStore, Option<Path>)` creates a minimal `TestDB`, root module, and `ExprCollector`, lowers one syntax path, and returns the expression store plus lowered path.
- `check_hir_to_ast(path, ignore_segments)` uses test-only `SEGMENT_LOWERING_MAP` from `lower/path.rs` to verify that every recorded HIR segment index maps back to the expected AST segment.
- `check_fail_lowering(path)` asserts invalid keyword placement fails path lowering.
- `check_path_lowering(path, expected)` pretty-prints the lowered path and compares it with `expect_test`.

## Control Flow

Each HIR-to-AST test constructs an AST path with `syntax::ast::make::path_from_text`, clears the thread-local segment map, lowers the path, then iterates recorded segment/index pairs. Ignored segments account for type-anchor syntax that is intentionally not represented as normal HIR path segments. For the rest, the test calls `hir_segment_to_ast_segment` and asserts exact AST segment equality.

Failure tests lower malformed paths where `self` or `crate` appear after ordinary segments and assert `None`. The final pretty-print test lowers `Fn::(A, B) -> C` and `Fn::(A, B)` and checks they become `Fn::<(A, B), Output = C>` and `Fn::<(A, B), Output = ()>`.

## Dependencies

The tests depend on `expect_test`, `test_fixture::WithFixture`, `TestDB`, `crate_def_map`, `ExpressionStore`, `ExprCollector`, `Path`, path pretty-printing, and `span::Edition`. They use `SEGMENT_LOWERING_MAP`, which exists only under `#[cfg(test)]` in the path lowering module.

## Integration Points

These tests validate a helper used by IDE semantic mapping, not just the lowered path shape. They also verify that the pretty-printer sees the expected generic argument representation produced by `lower_generic_args_from_fn_path`.

Because `lower_path` requires a collector and database context, the helper sets up a root module using the same `ExprCollector` path API that production lowering uses. This keeps tests close to actual query behavior while remaining scoped to a single path.

## Risks

The tests rely on the test-only thread-local map inside the implementation. That makes them effective for coupling checks, but also means they verify implementation synchronization rather than an external public contract. If the lowering implementation changes to avoid recording certain segments, the tests may need coordinated updates.

Coverage is intentionally narrow. It does not cover `$crate`, macro hygiene, local-inner-macro rewriting, grouped use trees, associated type bindings, return-type notation beyond the `Fn` path case, or source mapping for generic arguments.

## Test/Build Signals

These tests are direct test signals for path lowering. Passing them indicates basic segment recovery and invalid keyword rejection still work. They should be run with the `hir-def` test suite after modifying `lower/path.rs` or the path pretty-printer. Broader build signals are needed for macro hygiene and name-resolution-sensitive path behavior.
