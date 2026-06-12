# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2520.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `normalize_comments: true`, `format_code_in_doc_comments: true`. Fixture metrics: 13 lines, 7 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2520.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `format_code_in_doc_comments: true`.
