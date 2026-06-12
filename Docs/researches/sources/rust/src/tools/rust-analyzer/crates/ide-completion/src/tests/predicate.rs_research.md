# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/predicate.rs

## Purpose
This file tests completions in `where`-clause predicates and generic bounds. It verifies candidates at predicate starts, after type and lifetime predicates, inside higher-ranked `for` predicates, and on functions inside impl blocks.

## Important APIs/data structures
The tests import `expect_test::expect` and use `check` plus `check_with_base_items`. Fixtures exercise predicate syntax including type names, lifetimes, `for<...>` parameter lists, trait bounds, impl method where clauses, and stability-gated items from `std`.

## Control flow
Each test positions `$0` in a `where` clause or related generic predicate location. The harness renders completions and compares them with expected snapshots. Tests check both syntactic keyword availability and semantic filtering of types/traits in predicate-specific contexts.

## Dependencies
The file depends on generic predicate parsing, completion context classification for bounds, name resolution of type and trait candidates, lifetime handling, and rust-analyzer stability filtering for stable versus nightly/internal-feature fixtures.

## Integration points
Predicate completion is shared by item, function, impl, trait, and type-bound editing workflows. These tests connect completion's type-position contributor with the grammar for `where` predicates and higher-ranked trait bounds.

## Risks
Parser recovery around `for` bounds and incomplete predicate lists can shift the completion kind. Lifetime predicates need different candidates from type predicates, so broadening the context can introduce invalid suggestions. Stability gating can also regress if predicate completion bypasses filtering applied in other type positions.

## Test/build signals
The focused signal is the `predicate` test module. Important tests are `predicate_start`, `bound_for_type_pred`, `bound_for_lifetime_pred`, `bound_for_for_pred`, `param_list_for_for_pred`, `pred_on_fn_in_impl`, `pred_no_unstable_item_on_stable`, and `pred_unstable_item_on_nightly`.
