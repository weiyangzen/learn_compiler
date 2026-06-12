# Research: sources/rust-clippy/clippy_lints/src/misc_early/zero_prefixed_literal.rs

## Purpose
Implements `ZERO_PREFIXED_LITERAL`, warning on nonzero decimal integer literals that start with `0` and may be mistaken for octal syntax in other languages.

## Important APIs/Data Structures
The helper API is `check(cx, lit_span, lit_snip)`. It derives `trimmed_lit_snip` by removing leading underscores and zeroes from the snippet.

## Control Flow
The function emits a lint on the literal and adds a suggestion to remove the leading zeroes when decimal was intended. If the literal contains no `8` or `9`, it also suggests using `0o...` for octal intent.

## Dependencies
It depends on `EarlyContext`, `Span`, `span_lint_and_then`, and diagnostic suggestions. The parent dispatcher ensures the literal is decimal-looking, nonzero, and not binary/octal/hex.

## Integration Points
`misc_early/mod.rs` calls this for integer literals whose snippet does not start with `0x`, `0b`, or `0o`, whose parsed value is not zero, and whose snippet starts with `0`.

## Risks
The trimming includes underscores and zeroes from the start, which is suitable for the intended literal forms but relies on parent snippet validation. Applicability is `MaybeIncorrect` because either decimal or octal intent is possible.

## Test/Build Signals
Tests should cover decimal literals like `0123`, zero-only literals that should not lint, literals containing `8` or `9`, numeric separators, and macro-generated snippets skipped upstream.
