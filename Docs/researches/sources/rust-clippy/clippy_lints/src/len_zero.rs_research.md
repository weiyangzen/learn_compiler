# Research: sources/rust-clippy/clippy_lints/src/len_zero.rs

## Purpose
`len_zero.rs` implements `LEN_ZERO` and `COMPARISON_TO_EMPTY`. It replaces `.len()` comparisons to zero or one, and comparisons against `""` or `[]`, with clearer `.is_empty()` calls when the receiver type supports them.

## Important APIs/data structures
`LenZero` stores `msrv`. Helper functions include `span_without_enclosing_paren`, `is_empty_string`, `is_empty_array`, and `has_is_empty`. The nested helpers in `has_is_empty` verify inherent, dynamic trait, projection, deref-chain, array, slice, and string support while considering stability.

## Control flow
`check_expr` handles three syntactic forms: `if let` comparisons to empty slice/string patterns, `PartialEq` method calls, and binary comparisons. Binary comparison handling normalizes both operand orders and maps `== 0`, `!= 0`, `> 0`, `< 1`, `>= 1`, and related forms to optional `!` plus `.is_empty()`. `check_len` validates `.len()` and the literal value. `check_empty_expr` validates direct empty string/array comparisons and peels reference operators before suggesting.

## Dependencies
The lint depends on HIR expressions and patterns, type checking, trait implementation checks for `Deref`, MSRV/stability queries, source snippets, suggestion utilities, and diagnostic item names.

## Integration points
`lib.rs` registers `LenZero::new(conf)` as a late pass. It is related to `len_without_is_empty` because custom types without suitable `is_empty` will not be rewritten here.

## Risks
`has_is_empty` recursively follows deref targets with the compiler recursion limit, so unusual types may be skipped. Suggestions depend on span hygiene and parenthesis stripping. Stability checks can suppress newer `is_empty` APIs under low MSRV.

## Test/build signals
Tests should cover all comparison operators, operand orders, empty string/array comparisons, `if let` forms, deref types, dynamic traits, projections, MSRV gating, macro expansions, and parenthesized expressions. Build risks include stability and HIR pattern APIs.
