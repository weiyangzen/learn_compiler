# Research: sources/rustfmt/tests/source/unions.rs

## Purpose

This rustfmt source fixture exercises formatting of Rust `union` items across comments, attributes, visibility, generics, where clauses, field alignment, empty bodies, nested modules, long types, and adjacent non-union expressions.

## Important APIs and Data Structures

Important syntax elements include `union` declarations, public union fields, field attributes such as `#[rustfmt::skip]`, doc comments, line and block comments, generic bounds, `where` clauses, function-pointer field types, and struct literals inside `fn foo`.

## Control Flow

The formatter reads the fixture with `rustfmt-normalize_comments` and `rustfmt-wrap_comments` enabled, parses each item, preserves skip-marked fields, rewrites spacing and indentation, and emits normalized union bodies while keeping comments associated with the intended fields.

## Dependencies

It depends on rustfmt's parser bridge, item/field formatting code, comment normalization, width handling, and configuration directives embedded as leading comments.

## Integration Points

The file integrates with rustfmt's source/golden test harness: this source input is compared against the corresponding target output to guard union formatting regressions.

## Risks

Risks include comment displacement around attributes, accidental formatting of `#[rustfmt::skip]` fields, bad alignment for long field names and nested generic types, and incorrect brace handling for empty or comment-only unions.

## Test and Build Signals

Signals are rustfmt test-suite diffs for this fixture, especially under comment wrapping and normalized-comment options. The snippets are formatter inputs, so intentional odd spacing is expected.
