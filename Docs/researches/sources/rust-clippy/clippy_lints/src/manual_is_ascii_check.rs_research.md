# Research: sources/rust-clippy/clippy_lints/src/manual_is_ascii_check.rs

## Purpose
Implements `MANUAL_IS_ASCII_CHECK`, replacing ASCII range matches or range `.contains()` checks with dedicated `is_ascii_*` methods.

## Important APIs/Data Structures
`ManualIsAsciiCheck` stores MSRV. `CharRange` classifies lowercase, uppercase, alphabetic, digit, hex-letter, and hex-digit ranges. Helpers parse HIR pattern ranges and expression ranges.

## Control Flow
`check_expr` targets `matches!` expansions and closed range `.contains()` calls. It gates on method and const-method MSRVs, peels references from the checked argument, classifies the range, and calls `check_is_ascii` to suggest the matching method. For inferred function parameters, it can add a type annotation suggestion to preserve method resolution.

## Dependencies
Uses macro root matching, `higher::Range`, HIR patterns and literals, Rust type checking, const-context checks, and `Sugg`.

## Integration Points
Standalone late lint over expressions. It integrates with `matches!` macro recognition and Rust method availability via MSRV.

## Risks
Only exact ASCII ranges are recognized. Type annotation suggestions for inferred parameters add complexity and may be sensitive to span placement.

## Test/Build Signals
Tests should cover `matches!`, `.contains`, alphabetic and hex composite OR patterns, byte/char literals, const contexts, inferred params, and generic suppression.
