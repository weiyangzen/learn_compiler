# Research: sources/rust-clippy/clippy_lints/src/misc_early/mixed_case_hex_literals.rs

## Purpose
Implements the `MIXED_CASE_HEX_LITERALS` helper, warning when hexadecimal literal digits contain both lowercase `a..f` and uppercase `A..F`.

## Important APIs/Data Structures
The helper API is `check(cx, lit_span, suffix, lit_snip)`. It computes the numeric portion boundary while accounting for suffixes and optional separator underscores before suffixes.

## Control Flow
The function strips the suffix logically, skips too-short snippets, scans hex digits after `0x`, and tracks whether lowercase and uppercase hex letters have both appeared. On mixed case it emits a lint with help text offering all-lowercase and all-uppercase alternatives, preserving suffix style as `0xdigits_suffix` when a suffix exists.

## Dependencies
It depends on `EarlyContext`, `Span`, and `span_lint_and_help`. The parent dispatcher only calls it for integer snippets beginning with `0x`.

## Integration Points
`misc_early/mod.rs` invokes this from `check_lit` after token parsing and suffix extraction. It shares lint registration through the combined `MiscEarlyLints` pass.

## Risks
Suggestion formatting always uses an underscore before non-empty suffixes, which aligns with this helper's constructed help but may interact with suffix-style lints. It uses byte slicing and assumes ASCII hex literal syntax.

## Test/Build Signals
Tests should cover lowercase-only, uppercase-only, mixed-case, suffixed, separated-suffix, and digit-only hex literals. Build signals are minimal beyond AST literal parsing and diagnostic helper compatibility.
