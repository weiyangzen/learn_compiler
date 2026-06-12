# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_rounding.rs

## Purpose
This file implements `UNUSED_ROUNDING`, an early lint for whole-number float literals followed by `.ceil()`, `.floor()`, or `.round()`.

## Important APIs/Data Structures
- `UnusedRounding` is an early lint pass.
- `is_useless_rounding` returns the method name and replacement snippet when a literal float has zero fractional part.

## Control Flow
`check_expr` calls `is_useless_rounding`. The helper matches an AST method call, restricts the method to `ceil`, `floor`, or `round`, verifies the receiver is a semantic float literal, parses it after removing underscores, and requires `fract() == 0.0`. The lint replaces the whole method call with the original receiver snippet.

## Dependencies
It uses rustc AST expressions and method-call nodes, `rustc_span::Symbol`, Clippy diagnostics/source helpers, and symbol constants for rounding methods.

## Integration Points
Because literal syntax is sufficient, this runs as an early lint before type checking. It complements late numeric lints by using AST-level literal information.

## Risks
Parsing through `f64` is simple and may not model every literal suffix or edge case perfectly. The lint intentionally targets literal whole numbers only and misses constant expressions.

## Test/Build Signals
Tests should cover suffixed and unsuffixed literals, underscores, non-whole floats, non-literal receivers, and all three methods. Build signals are mainly AST `MethodCall` layout changes.
