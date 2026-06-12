# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/toggle_ignore.rs

## Purpose
This handler toggles `#[ignore]` on Rust test functions. When a test-related attribute is selected, it either inserts an ignore attribute after the test attribute or removes an existing ignore attribute.

## Important APIs/Data Structures
The entry point is `toggle_ignore(acc, ctx)`. The helper `has_ignore_attribute` scans function attributes. It uses `ast::Attr`, `ast::Fn`, `HasAttrs`, `AstNodeEdit::indent_level`, `AstToken`, and local utility `test_related_attribute_syn`.

## Control Flow
The assist finds an attribute at the cursor, climbs to the parent function, and asks `test_related_attribute_syn` for the relevant test attribute syntax. It captures the indentation of that attribute. If the function has no `ignore` attribute, it inserts a newline and `#[ignore]` immediately after the test-related attribute. If `#[ignore]` exists, it deletes the attribute and the following whitespace token when present.

## Dependencies
The handler is syntax-only except for the local utility that identifies test-related attributes. It depends on accurate attribute path text comparison for `ignore`.

## Integration Points
The assist registers as `AssistId::refactor("toggle_ignore")`, not a rewrite-specific ID. It integrates with test assist utilities so it should apply to test-related attributes rather than arbitrary function attributes.

## Risks
The ignore detection compares the attribute path text exactly to `ignore`, so unusual qualified or cfg-generated forms are not handled. Whitespace deletion after removing `#[ignore]` must not remove meaningful comments or unrelated trivia; the current logic deletes only the immediate whitespace token.

## Test/Build Signals
Tests cover the base insert case with indentation and the removal case where `#[ignore]` follows `#[test]`.
