# Research: sources/rust/src/tools/clippy/clippy_lints/src/to_digit_is_some.rs

## Purpose

Implements the style `TO_DIGIT_IS_SOME` lint, replacing `char.to_digit(radix).is_some()` with `char.is_digit(radix)`.

## Important APIs/Data Structures

`ToDigitIsSome` stores MSRV. The matcher supports both method form `c.to_digit(radix).is_some()` and function form `char::to_digit(c, radix).is_some()`.

## Control Flow

`check_expr` looks for zero-argument `is_some` method calls. It then inspects the receiver as either a `to_digit` method on a char-adjusted expression or a diagnostic-item call to `char_to_digit`. If not in const context or MSRV supports const `char::is_digit`, it emits a machine-applicable replacement.

## Dependencies

Depends on HIR method/call forms, type checking for `char`, diagnostic item resolution, const-context detection, MSRV constants, and snippet generation.

## Integration Points

Integrates with Rust char APIs and avoids suggesting a non-const replacement in const contexts on older MSRV.

## Risks

The lint only catches `.is_some()`, not equivalent `matches!` or `is_none` negations. Snippet quality determines applicability for complex arguments.

## Test/Build Signals

Tests should cover method and function forms, const contexts with MSRV gating, non-char receivers, imported functions, macro expansion, and complex radix expressions.
