# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/decimal_bitwise_operands.rs

## Purpose

Warns when decimal integer literals are used as operands of bitwise operations where binary, hexadecimal, or octal notation would better show the bit pattern.

## Important APIs/Data Structures

`check` filters to `&`, `|`, and `^`. `check_expr` peels blocks, casts, unary operators, and address-of before inspecting integer literals. `is_power_of_twoish`, `is_single_digit`, and `emit_lint` tune when decimal notation is acceptable.

## Control Flow

After a bitwise operator is found, both operands are recursively inspected for integer literals. Decimal literals are linted only when they are multi-digit and not a power of two or one less than a power of two. The diagnostic suggests equivalent binary, hex, and octal literals while preserving suffixes.

## Dependencies

Depends on `NumericLiteral`, source text recovery, rustc AST literal kinds, packed integer literals, Clippy diagnostics, and `DECIMAL_BITWISE_OPERANDS` from `operators/mod.rs`.

## Integration Points

Called by `Operators::check_expr` on binary and assign-op expressions outside expansions. It is purely syntactic aside from source-text parsing.

## Risks

The lint relies on recoverable source text and only recognizes literal expressions after a small set of wrappers. It intentionally allows common small masks and power-of-twoish constants.

## Test/Build Signals

Signals include UI tests for decimal masks, suffix preservation, nested casts/unary expressions, assignment operators, single digits, powers of two, and macro-generated code.
