# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/unneeded_field_pattern.rs

## Purpose
Implements `UNNEEDED_FIELD_PATTERN`, warning when struct pattern fields are explicitly matched with `_` where `..` would be shorter.

## Important APIs/Data Structures
`check(cx, pat)` inspects AST `PatKind::Struct`. It counts wildcard field patterns, extracts the type name from the path, and uses `SpanRangeExt` and `itertools::Itertools` to build help for non-wildcard fields.

## Control Flow
For struct patterns, it counts wildcard fields. If all listed fields are wildcards, it emits one lint on the whole pattern and suggests `Type { .. }`. If only some are wildcards, it lints each wildcard field and provides a fuller help message on the last one containing the retained fields plus `..`.

## Dependencies
Depends on early AST patterns, Clippy diagnostics, source-text extraction, and iterator formatting.

## Integration Points
Called from `MiscEarlyLints::check_pat`; relies on the parent to skip external macro patterns.

## Risks
Suggestions are help text rather than full machine edits for partial cases. Source extraction can fail for complex spans, and the type-name path assumes there is at least one segment.

## Test/Build Signals
Tests should cover all-wildcard structs, partial-wildcard structs, existing `..`, no wildcard fields, tuple structs, nested patterns, and source formatting that affects extracted field snippets.
