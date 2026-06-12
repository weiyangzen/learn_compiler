# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/tests/body.rs

## Purpose

`body.rs` tests lowering of Rust function bodies into expression-store HIR, pretty-print output, macro expansion safety, hygiene, desugarings, skipped bodies, range bound storage, and selected body data invariants. It also exposes helpers used by the nested block-scope test module.

## Important APIs and Data Structures

- Test helpers include `lower`, `pretty_print`, `def_map_at`, `check_block_scopes_at`, and `check_at`.
- The helpers use `TestDB`, `Body::of`, `DefWithBodyId`, `ModuleDefId`, `Edition`, `expect_test::Expect`, and fixture-position APIs.
- The nested `mod block;` delegates block def-map and block-scope tests to `body/block.rs`.
- Tests inspect `Expr`, `Array`, range lowering, binding counts, and pretty-printed HIR strings.

## Control Flow

Fixtures are parsed into a test database, the target module/function is found, body lowering is triggered through `Body::of`, and the result is either pretty-printed or examined directly. Macro recursion tests force expansion/lowering paths and use coverage marks to assert recursion limits or stack-safety paths. Format-args tests compare desugared HIR output across compiler-version gates. Some tests locate the cursor module and dump block def maps rather than comparing body text.

## Dependencies

The module depends on `expect_test`, `test_fixture`, `test_db`, `nameres::crate_def_map`, `DefDatabase`, HIR expression data, `ExprScopes`, source-map lookup, and coverage marks for macro-recursion regressions.

## Integration Points

These tests validate `expr_store` lowering, `pretty.rs`, `scope.rs`, macro expansion integration, block def-map construction, and format-args lowering. `body/block.rs` imports helper functions from this module, so helper signatures are shared test infrastructure.

## Risks

Expect strings are sensitive to pretty-printer formatting and HIR representation changes. Macro-recursion tests guard against stack overflows and recursion-limit regressions, so weakening them can hide serious robustness bugs. Format-args tests are version-sensitive and can fail when rustc format parsing or desugaring policy changes. Direct binding-count assertions encode assumptions about pattern-vs-variant disambiguation.

## Test/Build Signals

Signals are the individual `#[test]` cases: macro recursion coverage marks, for-loop and format-args desugar output, macro hygiene output, destructuring assignment through macros, record-variant shadowing, skipped-body placeholder printing, range-bound expression IDs, precedence printing, async parameter pattern lowering, and cfg-filtered array element output.
