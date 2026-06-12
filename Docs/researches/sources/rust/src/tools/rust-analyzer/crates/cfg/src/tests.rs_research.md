# Research: sources/rust/src/tools/rust-analyzer/crates/cfg/src/tests.rs

## Purpose
This file tests the `cfg` crate's parser equivalence, DNF conversion, inactive-reason output, enable-hint generation, and robustness over arbitrary generated expressions.

## Important APIs/Data Structures
Helpers include `parse_ast_cfg`, `assert_parse_result`, `check_dnf`, `check_why_inactive`, and `check_enable_hints`. The tests use `CfgExpr`, `CfgAtom`, `CfgOptions`, `DnfExpr`, `expect_test::Expect`, `arbitrary::Unstructured`, syntax AST nodes, and syntax-to-token-tree conversion utilities.

## Control Flow
Each parser-oriented helper parses a source snippet as a syntax file, finds the first `CfgPredicate`, converts it to a token tree, and checks both token-tree parsing and AST parsing. DNF helpers format `DnfExpr` back into a cfg attribute string and compare against expectations. The randomized test generates arbitrary `CfgExpr` values and ensures DNF construction does not panic.

## Dependencies
Tests depend on `expect-test`, `arbitrary`, `oorandom`, `intern`, `syntax`, and `syntax-bridge` with dummy span utilities. They also require the crate's `tt` and `syntax` parser paths to be available.

## Integration Points
These tests guard the public APIs exported from `cfg/src/lib.rs` and the implementation details in `cfg_expr.rs` and `dnf.rs`. They are the strongest local signal that both parser front ends behave the same.

## Risks
The helpers unwrap parsed syntax and predicate discovery, so malformed test snippets fail hard. Expected strings are sensitive to formatting order and conjunction/disjunction flattening behavior. The randomized test validates panic resistance, not semantic correctness.

## Test/Build Signals
Run with `cargo test -p cfg`. Named tests include `test_cfg_expr_parser`, `smoke`, `distribute`, `demorgan`, `nested`, `regression`, `hints`, `hints_impossible`, `why_inactive`, and `proptest`.
