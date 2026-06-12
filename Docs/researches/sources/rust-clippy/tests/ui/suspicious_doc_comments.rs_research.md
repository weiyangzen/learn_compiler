# Research: sources/rust-clippy/tests/ui/suspicious_doc_comments.rs

## Purpose
This Rust Clippy UI test exercises doc comments attached to expressions or statements instead of items. It enables or otherwise targets `clippy::suspicious_doc_comments`, `clippy::empty_line_after_doc_comments` and uses `sources/rust-clippy/tests/ui/suspicious_doc_comments.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 94 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `fn baz() {}`; `pub fn bar() {}`; `pub fn bar() {}`; `pub fn bar() {}`; `pub fn bar() {}`; `pub fn bar() {}`; `pub fn bar() {}`; `pub fn bar() {}`.
- Lint configuration references: `clippy::suspicious_doc_comments`, `clippy::empty_line_after_doc_comments`.

## Control Flow
- Execution or checking enters through `baz`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include contains checks (5); doc attributes (1); outer doc comments (16); inner doc comments (16).
- Annotated lines use `//~` expectations near the triggering expressions; there are 9 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_doc_comments.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::suspicious_doc_comments`, `clippy::empty_line_after_doc_comments`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 9 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![allow(unused)]`; `#![warn(clippy::suspicious_doc_comments)]`; `#![allow(clippy::empty_line_after_doc_comments)]`.

