# Research: sources/rust-clippy/clippy_lints/src/suspicious_xor_used_as_pow.rs

## Purpose
Implements the `SUSPICIOUS_XOR_USED_AS_POW` restriction lint. It warns when decimal numeric literals are combined with `^`, which may indicate confusion with exponentiation.

## Important APIs/Data Structures
`ConfusingXorAndPow` is a late lint. It uses `NumericLiteral::from_lit_kind` to ensure the right-hand numeric literal is decimal before warning.

## Control Flow
`check_expr` skips external macros and matches binary `BitXor` expressions where both sides are integer or float literals in the same syntax context. If the right literal parses as decimal, it emits a suggestion shaped as `left.pow(right)`.

## Dependencies
The lint depends on rustc HIR binary expressions, AST literal kinds, source snippets, numeric literal parsing, and Clippy diagnostics.

## Integration Points
It is intentionally literal-only and context-aware so bitmask-style hexadecimal or binary constants do not trigger.

## Risks
The suggested `.pow` form may need type adjustment and is marked `MaybeIncorrect`. Literal-only matching avoids many false positives but misses variables named like exponents.

## Test/Build Signals
No inline tests are present. UI tests should cover decimal integer/float literals, hexadecimal/binary exemptions, macro exclusions, context mismatches, and applicability of `.pow` suggestions.
