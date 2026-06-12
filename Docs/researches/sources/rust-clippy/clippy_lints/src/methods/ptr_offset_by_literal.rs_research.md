# Research: sources/rust-clippy/clippy_lints/src/methods/ptr_offset_by_literal.rs

## Purpose
Detects raw pointer offset methods called with integer literals where `add` or `sub` is clearer and often safer.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers include `get_literal_bits`, `expr_as_literal`, `format_isize_literal`, `peel_parens_str`, and a `Method` enum that formats method names.

## Control Flow
The check classifies the pointer offset method, extracts a literal signed offset, respects MSRV for pointer APIs, and emits either an `add` or `sub` suggestion. Negative literals are normalized through formatting helpers to avoid malformed snippets.

## Dependencies
Uses MSRV checks, constant/literal interpretation, snippets, HIR method-call data, and diagnostic applicability.

## Integration Points
Emits `PTR_OFFSET_BY_LITERAL`. The method dispatcher supplies the full call expression and MSRV after recognizing candidate pointer offset methods.

## Risks
Literal parsing, suffix handling, and parenthesized negative values are easy places for malformed suggestions. Non-literal or computed offsets are intentionally outside scope.

## Test/Build Signals
Tests should cover positive, negative, zero, suffixed, parenthesized, and boundary literals plus MSRV-disabled cases.
