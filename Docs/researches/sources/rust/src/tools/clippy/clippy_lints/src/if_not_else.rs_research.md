# Research: sources/rust/src/tools/clippy/clippy_lints/src/if_not_else.rs

## Purpose
This file implements `IF_NOT_ELSE`, a pedantic lint suggesting swapping `if`/`else` branches when the condition uses a leading `!` or a nonzero `!=` comparison.

## Important APIs/Data Structures
`IfNotElse` is a `LateLintPass`. `make_sugg` builds a replacement `if` expression by extracting snippets for the positive condition and swapping branch snippets while preserving indentation.

## Control Flow
`check_expr` matches `if cond { ... } else { block }`, requiring the else branch to be a block. It recognizes `!cond` and `lhs != rhs` where the right-hand side is not integer zero. The pass skips macro-expanded expressions and nested else-if clauses. It then emits either a machine-applicable suggestion or a help diagnostic.

## Dependencies
The implementation uses constant recognition for zero integer literals, HIR expression kinds, `is_else_clause`, source snippets with context, and indentation/reindent utilities.

## Integration Points
This is a standalone late lint pass. It works at HIR expression level but relies on source snippets to generate whole-expression replacements.

## Risks
The lint intentionally avoids `!= 0` because bit tests often read naturally that way. Suggestions depend on snippet availability and may be less reliable for complex macro/hygiene contexts, which are mostly filtered.

## Test/Build Signals
Tests should include unary not, `!=`, `!= 0`, else-if chains, macro-expanded ifs, multiline branches, comments, and formatting preservation.
