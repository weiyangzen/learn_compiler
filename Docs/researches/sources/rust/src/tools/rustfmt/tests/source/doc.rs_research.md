# Research: sources/rust/src/tools/rustfmt/tests/source/doc.rs

## Purpose
Documentation/frontmatter formatting fixture covering doc comments, doc attributes, examples, and markdown-like headers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 5 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `doc.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
