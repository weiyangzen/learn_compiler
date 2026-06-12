# Research: sources/rust-clippy/clippy_lints/src/misc_early/literal_suffix.rs

## Purpose
Implements suffix-style checks for the paired `SEPARATED_LITERAL_SUFFIX` and `UNSEPARATED_LITERAL_SUFFIX` restriction lints. It enforces either `123i32` or `123_i32` style depending on which lint is enabled.

## Important APIs/Data Structures
The helper API is `check(cx, lit_span, lit_snip, suffix, sugg_type)`. It operates on the literal snippet and suffix string supplied by the parent literal dispatcher.

## Control Flow
The function ignores unsuffixed literals. It computes the byte index immediately before the suffix; if that byte is `_`, it reports separated suffix style and suggests removing the underscore. Otherwise it reports unseparated suffix style and suggests inserting an underscore before the suffix.

## Dependencies
It depends on `EarlyContext`, `Span`, `span_lint_and_then`, and `Applicability::MachineApplicable`. The parent module supplies valid snippets and suffixes derived from token literal kinds.

## Integration Points
`misc_early/mod.rs` calls this helper for integer literals with signed/unsigned suffixes and floating literals with suffixed float types.

## Risks
The logic assumes the suffix is at the end of the source snippet and uses byte indices; incorrect snippets from macro expansions or unusual literal formatting could produce incorrect suggestions. The parent guards against non-source-like snippets by requiring a digit-starting snippet.

## Test/Build Signals
Tests should cover integer and float suffixes with and without underscores, unsuffixed literals, numeric separators inside the literal body, and macro-generated literals that should be skipped by the parent dispatcher.
