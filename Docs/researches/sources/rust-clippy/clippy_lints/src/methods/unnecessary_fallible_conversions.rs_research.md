# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_fallible_conversions.rs

## Purpose
Detects fallible conversions where an infallible conversion is available.

## Important APIs/Data Structures
Important types include `SpansKind` for suggestion span layout and `FunctionKind` for conversion API families. Entry points are `check_method` for method calls and `check_function` for free/function-style calls.

## Control Flow
Shared helper `check` inspects input/output conversion types and determines whether `into`/`from` can replace `try_into`/`try_from` style APIs. It then emits suggestions tailored to method or function syntax.

## Dependencies
Uses type checking, diagnostic item/path resolution, spans, snippets, and `span_lint_and_then`.

## Integration Points
Emits `UNNECESSARY_FALLIBLE_CONVERSIONS`. The parent methods lint calls method-specific handling, while function-call linting can call `check_function`.

## Risks
The lint must verify infallibility through type relationships rather than names alone. Generic inference and turbofish syntax can make suggestions fragile.

## Test/Build Signals
Tests should include `try_into`, `try_from`, function and method syntax, generic cases, conversions that remain fallible, and applicability of type annotations.
