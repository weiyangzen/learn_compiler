# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_clear.rs

## Purpose
Detects truncating supported collection/string types to length zero and suggests calling `.clear()`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, arg, method_span)`. It recognizes `Vec`, `VecDeque`, `OsString`, and the `String` lang item, and uses `is_integer_literal(arg, 0)`.

## Control Flow
The receiver type is adjusted and references are peeled. The diagnostic name or lang item determines whether the receiver supports `clear`. If the argument is integer literal zero, it emits `MANUAL_CLEAR` and rewrites only the method suffix span to `clear()`.

## Dependencies
Uses Clippy diagnostics, diagnostic-name lookup, integer literal helper, HIR expressions, lang items, and spans.

## Integration Points
Called from the method lint pass for truncation-like calls. The caller supplies `method_span` so the receiver expression is preserved exactly.

## Risks
The lint is narrow to avoid suggesting `clear()` on arbitrary `truncate`-like APIs. It only detects literal zero, not constants.

## Test/Build Signals
Tests should include all supported receiver types, borrowed receivers, nonzero truncate calls, constant zero if intentionally unsupported, and custom types with `truncate`.
