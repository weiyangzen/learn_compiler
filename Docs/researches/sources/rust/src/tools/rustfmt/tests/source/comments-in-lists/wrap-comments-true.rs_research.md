# Research: sources/rust/src/tools/rustfmt/tests/source/comments-in-lists/wrap-comments-true.rs

## Purpose
Rustfmt comment-handling fixture covering line, block, doc, unicode, width, and placement-sensitive comments.

## Important APIs/Data Structures
Declared Rust items: `enum E`, `enum E2`, `enum E3`, `struct S`, `struct S2`, `struct S3`, `fn foo`, `fn foo2`, `fn foo3`, `fn main`. Rustfmt option markers: `normalize_comments: true`, `wrap_comments: true`. Fixture metrics: 130 lines, 58 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `foo`, `foo2`, `foo3`, `main`; match expressions provide branch-formatting coverage.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `comments-in-lists/wrap-comments-true.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `wrap_comments: true`.
