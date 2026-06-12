# Research: sources/rust/src/tools/clippy/clippy_lints/src/string_patterns.rs

## Purpose

Implements `MANUAL_PATTERN_CHAR_COMPARISON` and `SINGLE_CHAR_PATTERN` for string pattern methods.

## Important APIs/Data Structures

`StringPatterns` carries MSRV. `PATTERN_METHODS` lists string methods and the argument index containing a pattern. Helper functions convert single-character string literals to char literals, collect comparable char spans from closure predicates or `matches!`, and gate array-of-char suggestions on MSRV.

## Control Flow

`check_expr` selects method calls on adjusted `&str` receivers whose method is in `PATTERN_METHODS`. It first checks for a single-character string literal argument, then checks whether a closure argument manually compares the parameter against chars using `==`, `||`, or `matches!`. Diagnostics suggest a char or array of chars.

## Dependencies

Depends on HIR method calls, adjusted receiver types, `str_literal_to_char_literal`, eager/lazy evaluation safety, macro matching, visitors, itertools joining, MSRV constants, and diagnostic suggestions.

## Integration Points

Runs in late linting so receiver type and char expression type are known. It integrates with Rust pattern APIs that accept `Pattern`, and uses MSRV for `[char; N]` pattern support.

## Risks

The manual-comparison detector intentionally aborts on mixed or complex predicates to avoid changing behavior. Unicode string literal conversion is intentionally limited. Suggestions assume the closure is pure and only represents pattern membership.

## Test/Build Signals

Tests should cover all listed pattern methods, argument positions for `splitn` and `replacen`, char literals, ASCII single-character strings, closures with one or many comparisons, `matches!`, MSRV gating, and complex predicates that should not lint.
