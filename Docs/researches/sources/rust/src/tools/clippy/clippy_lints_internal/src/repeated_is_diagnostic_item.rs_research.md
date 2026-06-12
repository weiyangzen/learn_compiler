# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/repeated_is_diagnostic_item.rs

## Purpose
This internal lint finds repeated `MaybeDef::is_diag_item` or `TyCtxt::is_diagnostic_item` queries against the same receiver/definition and recommends querying the diagnostic name once.

## Important APIs/Data Structures
The pass is `RepeatedIsDiagnosticItem`. It uses extractors for direct and nested calls: `extract_is_diag_item`, `extract_is_diagnostic_item`, `extract_nested_is_diag_item`, and `extract_nested_is_diagnostic_item`. Suggestions use snippets, indentation, `eq_expr_value`, and multipart replacements.

## Control Flow
`check_block` scans adjacent `if` statements and `if` expressions at block tail, compares extracted receivers and contexts, and inserts a temporary placeholder name before the first statement. `check_expr` handles `||`, negated `&&`, and `if/else if` chains. The code emits either `matches!(...)` replacements for compact boolean expressions or multipart suggestions for control-flow sequences.

## Dependencies
It depends on `internal_paths::MAYBE_DEF`, `clippy_utils::res`, expression visitors, `if_sequence`, snippet helpers, and rustc HIR block/expression APIs.

## Integration Points
Registered as a late pass in `lib.rs`. It enforces performance style for Clippy code that frequently checks diagnostic items.

## Risks
Suggestions for control-flow sequences use placeholder variable names and `Applicability::HasPlaceholders`. Equivalence checks must be conservative because reusing a query result is only valid when the receiver and context/def-id expressions are semantically the same.

## Test/Build Signals
Tests should cover OR chains, negated AND chains, adjacent `if`s, `else if` ladders, nested conditions, and cases with different receivers that must not lint.
