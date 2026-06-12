# Research: sources/rust-clippy/clippy_lints/src/precedence.rs

## Purpose
Warns on expressions where operator or closure-call precedence may be unclear, and suggests parentheses.

## Important APIs/Data Structures
Defines `PRECEDENCE`, `PRECEDENCE_BITS`, and the early lint pass `Precedence`. Helpers include `get_bin_opt`, `is_bit_op`, and `lint_for`.

## Control Flow
For binary expressions, the pass only proceeds when the outer operator is bitwise or shift. It checks whether child binary operators are arithmetic, shift, or bitwise and suggests parenthesizing one or both sides. For method calls on closures, it suggests wrapping the closure.

## Dependencies
Uses rustc AST expression kinds, operator enums, snippets, applicability, and early diagnostics.

## Integration Points
Runs as an early lint pass before HIR lowering. It classifies all-bitwise mixes as `PRECEDENCE_BITS`; mixed arithmetic/bitwise cases use `PRECEDENCE`.

## Risks
It is readability-oriented and may report expressions that are semantically correct. It skips expansion spans.

## Test/Build Signals
Tests should cover bitwise/shift mixes, arithmetic child operators, one-sided and two-sided parentheses, closure method calls, macro exclusions, and correct lint ID selection.
