# Research: sources/rust/src/tools/rustfmt/tests/source/wrap_comments_should_not_imply_format_doc_comments.rs

## Purpose

This fixture ensures that enabling `rustfmt-wrap_comments: true` does not implicitly enable doc-comment reformatting. It protects the distinction between ordinary comment wrapping and markdown/rustdoc code block handling.

## Important APIs and Data Structures

Important structures are outer doc comments containing markdown headings and fenced Rust examples, a long doc-comment sentence, and two tiny functions. The configuration directive at the top is the main input API for rustfmt.

## Control Flow

Rustfmt reads the wrap-comments setting, formats function bodies and regular layout, but should avoid rewriting doc comments as if `format_doc_comments` were enabled. The code block inside the doc comment is deliberately part of the formatting surface.

## Dependencies

Dependencies are rustfmt comment handling, markdown-aware doc-comment behavior, and parser support for doc attributes. There are no external Rust dependencies.

## Integration Points

The file integrates with rustfmt regression tests around comment wrapping options. It catches accidental coupling between `wrap_comments` and doc-comment formatting.

## Risks

The main risk is editing the long sentence or fenced block so the fixture no longer exercises the option boundary. Another risk is assuming the code block should be normalized when this file exists to prevent that behavior.

## Test and Build Signals

The useful signal is a rustfmt source/target test. Doctests and compilation are not the intended validation path.
