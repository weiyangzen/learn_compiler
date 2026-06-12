# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/mixed_case_hex_literals.rs

## Purpose
Implements the helper for `MIXED_CASE_HEX_LITERALS`, warning when hexadecimal digit letters mix lowercase and uppercase forms.

## Important APIs/Data Structures
The public helper is `check(cx, lit_span, suffix, lit_snip)`. It computes the numeric portion by removing an optional suffix and optional separating underscore, then tracks lowercase and uppercase hex letters.

## Control Flow
After determining the end of the numeric portion, it scans bytes after `0x`. Once both lowercase `a..f` and uppercase `A..F` are seen, it emits a help message with lower-case and upper-case alternatives, preserving suffix style.

## Dependencies
Depends on `EarlyContext`, `Span`, `span_lint_and_help`, and the parent lint declaration.

## Integration Points
Called only from `MiscEarlyLints::check_lit` for integer literals whose snippet starts with `0x`.

## Risks
It assumes the parent supplied a valid hex literal snippet. Suffix formatting must be reconstructed carefully; current suggestions always use `_suffix` when a suffix exists.

## Test/Build Signals
Tests should cover lowercase-only, uppercase-only, mixed-case, suffixed and unsuffixed hex literals, separators inside literals, and very short malformed-looking snippets that should not panic.
