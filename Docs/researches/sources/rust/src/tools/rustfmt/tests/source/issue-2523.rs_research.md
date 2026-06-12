# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2523.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn fn`, `fn foo`. Rustfmt option markers: `normalize_comments: true`, `format_code_in_doc_comments: true`. Fixture metrics: 18 lines, 16 comment/doc lines, 2 macro-call occurrences detected.

## Control Flow
named functions include `fn`, `foo`.

## Dependencies
macro calls: `some_macro`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2523.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `format_code_in_doc_comments: true`.
