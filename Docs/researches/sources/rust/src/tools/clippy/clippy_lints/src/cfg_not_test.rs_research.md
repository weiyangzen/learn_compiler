# Research: sources/rust/src/tools/clippy/clippy_lints/src/cfg_not_test.rs

## Purpose
This file implements `CFG_NOT_TEST`, warning on `#[cfg(not(test))]`-style conditions that can make code disappear under tests in surprising ways.

## Important APIs/data structures
It is an early lint pass registered with `declare_lint_pass!(CfgNotTest => [CFG_NOT_TEST])`. `contains_not_test` recursively inspects `CfgEntry` values for a `not(test)` condition.

## Control flow
`check_attributes` scans early parsed attributes. For `cfg` attributes, it parses the meta structure and calls `contains_not_test`. The helper tracks whether traversal is currently under a `not` predicate and returns true when it sees the `test` predicate inside that negation.

## Dependencies
The file depends on rustc AST attribute structures, early lint pass infrastructure, `CfgEntry`, symbols, and Clippy diagnostics.

## Integration points
Because it is an `EarlyLintPass`, it runs before type checking and catches attribute-level syntax independent of later HIR lowering.

## Risks
The lint is syntactic and does not evaluate full cfg expressions or target configuration. Recursive handling must avoid both missing nested `not(test)` and flagging unrelated `test` occurrences.

## Test/build signals
Tests should cover direct `cfg(not(test))`, nested `all/any`, positive `cfg(test)`, unrelated `not(feature = ...)`, and attribute parsing edge cases.
