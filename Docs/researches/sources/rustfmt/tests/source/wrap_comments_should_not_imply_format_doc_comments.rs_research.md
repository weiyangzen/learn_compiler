# Research: sources/rustfmt/tests/source/wrap_comments_should_not_imply_format_doc_comments.rs

## Purpose

This fixture ensures enabling `wrap_comments` does not implicitly reformat doc comments and fenced doctest code.

## Important APIs and Data Structures

Important elements are `rustfmt-wrap_comments: true`, doc comments with a Markdown code fence, inner `#` doctest setup lines, and a long doc-comment sentence.

## Control Flow

Rustfmt wraps ordinary comments according to configuration but must avoid treating doc comments as fully formatable Markdown/code just because wrapping is enabled.

## Dependencies

It depends on rustfmt's distinction between normal comments, doc comments, Markdown fences, and doctest hidden lines.

## Integration Points

The file integrates with comment formatting tests that guard doc-comment stability.

## Risks

Risks include breaking doctest code fences, reflowing hidden setup lines, or wrapping doc comments when the separate doc-comment formatting option is disabled.

## Test and Build Signals

Signals are rustfmt fixture diffs showing doc comments remain structurally intact.
