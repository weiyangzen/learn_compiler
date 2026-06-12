# Research: sources/rust-clippy/clippy_lints/src/non_zero_suggestions.rs

## Purpose
Suggests preserving `NonZero` integer types when converting `nonzero.get()` through integer conversion functions, especially in division and remainder operands.

## Important APIs/Data Structures
Defines `NON_ZERO_SUGGESTIONS`. `get_target_non_zero_type` maps primitive integer result types to the matching `NonZero*` type name. `suggest_non_zero_conversion` emits the replacement.

## Control Flow
`check_expr` gives binary division/remainder RHS checks machine applicability, and checks other non-binary-parent expressions with lower confidence. `check_non_zero_conversion` matches a one-argument call whose argument is a `.get()` method call on a diagnostic `NonZero` struct. It reads the target expression type and receiver type, strips the `.get()` portion from the snippet, then suggests `NonZeroX::from(receiver)`.

## Dependencies
Uses HIR calls/methods/binary expressions, typeck types, diagnostic item `NonZero`, source snippets, symbols, and rustc integer type enums.

## Integration Points
This lint pairs with arithmetic/division safety work by preferring nonzero-typed RHS values.

## Risks
The suggested type name is unqualified, so imports may be needed. Non-binary contexts are `MaybeIncorrect` because semantic intent is less certain.

## Test/Build Signals
Tests should cover all integer widths/signs, division and remainder, non-binary calls, imported conversions, nested receivers, macro snippets, and applicability differences.
