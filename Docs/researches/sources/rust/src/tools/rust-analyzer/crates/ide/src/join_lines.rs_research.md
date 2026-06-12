# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/join_lines.rs

## Purpose

This file implements the IDE "Join Lines" action. It removes selected newline characters while applying Rust-aware cleanup for whitespace, commas, braces, comments, use trees, trivial blocks, and split assignments.

## Important APIs/Data Structures

- `JoinLinesConfig` toggles `join_else_if`, `remove_trailing_comma`, `unwrap_trivial_blocks`, and `join_assignments`.
- `join_lines` is the crate-internal entry point and returns a `TextEdit`.
- `remove_newlines` and `remove_newline` perform token-level newline replacement.
- `join_single_expr_block`, `join_single_use_tree`, and `join_assignments` implement structural rewrites.
- `compute_ws` decides whether neighboring syntax kinds need a space.

## Control Flow

`join_lines` normalizes an empty range to the next newline after the cursor, builds an edit, finds the covering syntax element, and visits tokens under it. `remove_newlines` computes each newline offset inside the requested range and avoids offsets already invalidated by previous edits.

`remove_newline` first handles newlines inside non-whitespace tokens, including string literal quote boundaries. For whitespace tokens between syntax elements, it removes trailing commas before closing delimiters, joins adjacent `if` expressions as `else if`, joins split `let` assignments, unwraps trivial blocks or single-use-tree braces when configured, joins adjacent comments by deleting the second comment prefix, and otherwise replaces whitespace with spacing from `compute_ws`.

## Dependencies

The module depends on `ide_assists::utils::extract_trivial_expression`, `ide_db::syntax_helpers::node_ext::expr_as_name_ref`, `itertools::Itertools`, syntax AST/token APIs, and `ide_db::text_edit::{TextEdit, TextEditBuilder}`.

## Integration Points

`Analysis::join_lines` in `lib.rs` parses the target file and calls this function. The result is an editor text edit that updates cursor offsets through normal `TextEdit` mechanics.

## Risks

The action is intentionally heuristic. Incorrect structural detection could remove necessary braces, commas, or assignment syntax. String literal handling must avoid inserting spaces inside quote boundaries. Selection ranges can include multiple newlines, so edit invalidation checks are important to avoid overlapping edits.

## Test/Build Signals

The test module covers comma removal, lambda and trivial block unwrapping, match-arm comma insertion, use tree joining, comment joining, selection-based joins, assignment joining, string literal cases, and many whitespace edge cases. Coverage markers document important branches such as already-initialized assignments and existing `else`.
