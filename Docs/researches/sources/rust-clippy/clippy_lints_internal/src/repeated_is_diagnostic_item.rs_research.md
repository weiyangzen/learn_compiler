# Research: sources/rust-clippy/clippy_lints_internal/src/repeated_is_diagnostic_item.rs

## Purpose

This internal lint detects repeated diagnostic item queries against the same receiver or definition. It recommends querying once with `MaybeDef::opt_diag_name` or `TyCtxt::get_diagnostic_name` and comparing the returned symbol.

## Important APIs/Data Structures

It declares `REPEATED_IS_DIAGNOSTIC_ITEM` and a unit late pass. The key extractors are `extract_is_diag_item`, `extract_is_diagnostic_item`, and their nested variants. `NOTE` explains the performance motivation. Suggestions are built from snippets, indentation, and multipart replacement spans.

## Control Flow

`check_expr` handles boolean `||`, negated `&&`, and `if`/`else if` chains. `check_block` handles adjacent `if` statements in the same block. Each path extracts the first relevant call from conditions, verifies equal context-sensitive receiver inputs with `eq_expr_value`, and emits either a `matches!` replacement or a multipart suggestion that introduces a placeholder local binding before the first statement.

## Dependencies

The module depends on `internal_paths::MAYBE_DEF`, `clippy_utils::res::{MaybeDef, MaybeTypeckRes}`, source snippet helpers, `for_each_expr`, `eq_expr_value`, `if_sequence`, `sym`, rustc HIR nodes, and forced trimmed type printing.

## Integration Points

`lib.rs` registers the pass. It integrates with Clippy utility traits for definition resolution and targets common internal patterns that query diagnostic names in Clippy lint code.

## Risks

The lint intentionally uses placeholder variable names for multi-statement suggestions, making some applicability `HasPlaceholders`. It only compares repeated calls when receiver and context expressions are equal under `eq_expr_value`; side effects or more complex control flow can evade it. Nested extraction stops at the first matching call in a condition.

## Test/Build Signals

Tests should cover OR chains, negated AND chains, `if` chains, adjacent `if` statements, both `MaybeDef` and `TyCtxt` APIs, nonmatching receivers, and generated suggestions. Builds catch changes in HIR expression forms and Clippy resolution traits.
