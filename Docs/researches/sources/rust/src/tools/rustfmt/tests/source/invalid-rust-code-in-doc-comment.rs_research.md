# Research: sources/rust/src/tools/rustfmt/tests/source/invalid-rust-code-in-doc-comment.rs

## Purpose
Rustfmt comment-handling fixture covering line, block, doc, unicode, width, and placement-sensitive comments.

## Important APIs/Data Structures
Declared Rust items: `fn a`, `struct a`. Rustfmt option markers: `format_code_in_doc_comments: true`. Fixture metrics: 20 lines, 12 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `a`; conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `invalid-rust-code-in-doc-comment.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `format_code_in_doc_comments: true`.
