# Research: sources/rust-clippy/clippy_lints/src/comparison_chain.rs

## Purpose
This file implements `COMPARISON_CHAIN`, a pedantic lint that suggests replacing `if`/`else if` comparison chains with a `match` on `cmp`.

## Important APIs and Data Structures
- `ComparisonChain` is a stateless late lint pass.
- `check_expr` analyzes top-level `if` chains using `if_sequence`.
- `kind_is_cmp` restricts accepted operators to `<`, `>`, and `==`.
- `SpanlessEq` compares operands independent of spans.
- `Sugg` constructs the placeholder `match lhs.cmp(&rhs) {...}` suggestion.

## Control Flow
The pass ignores macro-expanded expressions, else-clause subexpressions, and const contexts. It extracts condition and block sequences and requires at least two explicit comparison conditions plus a final else block. Adjacent conditions must both be binary comparisons over the same operands, either in fixed or transposed order. Duplicate operator use is only allowed for transposed non-equality comparisons. The compared type must implement `Ord`. The emitted suggestion is intentionally placeholder-based.

## Dependencies
The file uses Clippy helpers for `if_sequence`, const-context checks, else-clause detection, trait implementation checks, expression equality, and suggestions. Rustc dependencies include HIR expressions, binary operators, lint pass APIs, syntax contexts, and the `Ord` diagnostic item.

## Integration Points
The lint is registered as a standalone `LateLintPass` and emits `COMPARISON_CHAIN`. It depends on type checking to verify `Ord`, because `cmp` is only suitable for totally ordered types.

## Risks
The suggestion is not machine-applicable and does not synthesize the full match body. Operand equality across side-effecting expressions is checked syntactically, but rewriting duplicated expressions to one `cmp` call may still alter evaluation count if a user applies it manually without care. Non-`Ord` partial comparisons are intentionally skipped.

## Test and Build Signals
Tests should cover greater/less/equal chains, transposed operands, missing else branches, same comparison repeated, non-`Ord` types, const contexts, macro expansion, and nested else-if chains. Build signals include changes in `if_sequence`, trait checking helpers, and HIR binary operator APIs.
