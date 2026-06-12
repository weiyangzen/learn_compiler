# Research: sources/rust-clippy/clippy_lints/src/misc_early/unneeded_field_pattern.rs

## Purpose
Implements `UNNEEDED_FIELD_PATTERN`, which warns when struct pattern fields are explicitly matched with `_` where `..` would be shorter and clearer.

## Important APIs/Data Structures
The helper API is `check(cx, pat)`. It inspects `PatKind::Struct`, counts field patterns whose `field.pat.kind` is `PatKind::Wild`, and uses `SpanRangeExt` plus `itertools::Itertools` to build help text from non-wild fields.

## Control Flow
For a struct pattern where all listed fields are wildcards, it emits one lint on the full pattern with help suggesting `Type { .. }`. If only some fields are wildcarded, it emits lint(s) on wildcard fields; for the last wildcard it provides help showing the non-wild fields followed by `..`.

## Dependencies
It depends on rustc AST struct pattern representation, Clippy diagnostics, source-text extraction from spans, and `itertools` formatting.

## Integration Points
The parent `misc_early` pass calls this from `check_pat`, so it runs before type checking and before match exhaustiveness semantics are available.

## Risks
Suggestions are help-only rather than direct machine-applicable replacements for partial cases, because reconstructing full struct patterns from source can be brittle. The all-wildcard path assumes the final path segment is a readable type name.

## Test/Build Signals
Tests should cover all-wildcard struct patterns, mixed field patterns, fields with shorthand or nested patterns, comments or unusual formatting, and macro-generated patterns skipped by the parent.
