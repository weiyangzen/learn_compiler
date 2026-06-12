# Research: sources/rust/src/tools/clippy/clippy_lints/src/comparison_chain.rs

## Purpose
This file implements `COMPARISON_CHAIN`, suggesting `match x.cmp(&y)` for repetitive `if`/`else if` comparison chains.

## Important APIs/data structures
It uses `if_sequence` to flatten an if chain, `SpanlessEq` to compare operands independent of spans, `kind_is_cmp` to restrict operators, `implements_trait` to require `Ord`, and `Sugg` for placeholder replacement text.

## Control flow
`check_expr` skips macro expansions, nested else-clause nodes, and const contexts. It requires at least two conditions and a final else block. Adjacent conditions must be `<`, `>`, or `==` comparisons over the same operands, either in the same order or transposed, without duplicate equality checks. If the left operand type implements `Ord`, it suggests a placeholder `match lhs.cmp(&rhs) { ... }` rewrite.

## Dependencies
It depends on rustc HIR expression forms, trait lookup, Clippy expression equality, const-context detection, suggestion helpers, and diagnostics.

## Integration points
It is a standalone late expression lint and relies on Clippy's shared `if_sequence` and else-clause helpers.

## Risks
The emitted suggestion has placeholders because preserving branch bodies and ordering is non-trivial. Operand equality and trait checks prevent many false positives, but semantic side effects in repeated operands remain an important consideration.

## Test/build signals
Tests should cover greater/less/equal chains, transposed operands, missing final else, non-`Ord` types, const contexts, nested else clauses, side-effecting operands, and placeholder suggestion output.
