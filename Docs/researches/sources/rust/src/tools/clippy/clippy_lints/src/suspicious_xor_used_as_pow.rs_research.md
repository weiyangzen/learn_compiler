# Research: sources/rust/src/tools/clippy/clippy_lints/src/suspicious_xor_used_as_pow.rs

## Purpose

Implements the restriction `SUSPICIOUS_XOR_USED_AS_POW` lint, warning when decimal numeric literals are combined with `^`, which may indicate mistaken exponentiation.

## Important APIs/Data Structures

The pass is stateless and uses HIR binary expressions, `BinOpKind::BitXor`, literal kinds, `NumericLiteral`, and source snippets to confirm the right-hand literal is decimal.

## Control Flow

`check_expr` skips external macros, requires a bitwise XOR between two integer or float literals with the same syntax context, checks decimal spelling on the right operand, and suggests `left.pow(right)` as a maybe-incorrect verbose suggestion.

## Dependencies

Depends on HIR literals, rustc AST literal kinds, Clippy numeric literal parsing, lint context macro checks, and diagnostic suggestions.

## Integration Points

Runs as a late lint but does not need type-level operator resolution. It complements suspicious-operator checks by targeting a common cross-language misconception.

## Risks

The suggestion may not type-check for floats or for integer suffix combinations without further adjustment. The lint intentionally avoids non-decimal numeric notation, where XOR intent is more likely.

## Test/Build Signals

Tests should cover decimal integer literals, float literals, hexadecimal/binary suppression, macro suppression, suffixes, same-context requirements, and cases where variables prevent linting.
