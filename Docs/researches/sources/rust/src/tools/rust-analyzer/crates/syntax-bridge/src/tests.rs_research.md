# Research: sources/rust/src/tools/rust-analyzer/crates/syntax-bridge/src/tests.rs

## Purpose
This file tests punctuation spacing produced by `syntax_node_to_token_tree`.

## Important APIs/Data Structures
`check_punct_spacing` parses a Rust fixture with annotation comments, converts the syntax tree to a token tree, and compares punctuation `Spacing` values against extracted annotations. It uses `FxHashMap<TextRange, Spacing>` to track expected positions.

## Control Flow
The test parses a fixture into `ast::SourceFile`, converts it with `DummyTestSpanMap`, extracts `Alone` and `Joint` annotations, then walks the produced token tree with `tt::buffer::Cursor`. Each punctuation leaf whose span range has an annotation is checked and removed from the map. The test fails if any annotation remains unchecked.

## Dependencies
The file depends on `rustc_hash::FxHashMap`, `span::Span`, `syntax::{AstNode, ast}`, `test_utils::extract_annotations`, `tt` leaves and cursor APIs, and crate exports such as `syntax_node_to_token_tree`, `DocCommentDesugarMode`, and dummy span utilities.

## Integration Points
This test guards the syntax-to-token-tree side of the bridge, especially how adjacent punctuation and generic/lifetime syntax are represented for macro consumers.

## Risks
The test is span-range driven, so conversion changes that alter token ranges can cause failures even if token text still looks correct. It also focuses on punctuation spacing and does not cover all token-tree conversion behavior.

## Test/Build Signals
The `punct_spacing` test covers arithmetic, comparison, assignment, boolean operators, paths, use trees, lifetimes, turbofish-like syntax, const generic braces, and adjacent semicolons. A clean test run indicates expected `Joint` versus `Alone` spacing for these cases.
