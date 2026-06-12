# Research: sources/rust/src/tools/rustfmt/tests/source/doc-comment-with-example.rs

## Purpose
Rustfmt comment-handling fixture covering line, block, doc, unicode, width, and placement-sensitive comments.

## Important APIs/Data Structures
Declared Rust items: `fn foo`. Rustfmt option markers: `format_code_in_doc_comments: true`. Conditional forms present: `#![cfg_attr(not(dox), feature(cfg_target_feature, target_feature, stdsimd))]`, `#![cfg_attr(not(dox), no_std)]`. Fixture metrics: 12 lines, 10 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `doc-comment-with-example.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `format_code_in_doc_comments: true`.
