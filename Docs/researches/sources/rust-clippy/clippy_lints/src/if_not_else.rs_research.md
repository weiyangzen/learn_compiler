# Research: sources/rust-clippy/clippy_lints/src/if_not_else.rs

## Purpose

`if_not_else.rs` warns when an `if` with an `else` branch uses a negated condition that could be made clearer by swapping branches.

## Important APIs/Data Structures

The pass is `IfNotElse`. The helper `make_sugg` builds a branch-swapping suggestion from condition and block snippets while preserving indentation.

## Control Flow

`check_expr` matches `if cond { then } else { block }` where the else branch is a block. It accepts unary `!cond` and binary `lhs != rhs`, but skips `!= 0` integer checks. It ignores expanded spans and nested else-if clauses, then suggests either `if cond { else } else { then }` or `if lhs == rhs { else } else { then }`.

## Dependencies

Dependencies include integer constant detection, else-clause detection, snippet-with-context helpers, reindentation helpers, HIR if/binary/unary expressions, and Clippy diagnostics.

## Integration Points

This is an expression-level pedantic readability lint and is independent of the broader `ifs` copy/paste lint family.

## Risks

Suggestion risk involves preserving formatting, comments, and side-effect readability when branch order is meaningful to humans. The `!= 0` exception avoids common bit-test idioms.

## Test/Build Signals

Tests should cover unary not, nonzero `!=`, zero `!=` exemption, else-if exemption, macro expansion, indentation, multiline branches, and suggestion output.
