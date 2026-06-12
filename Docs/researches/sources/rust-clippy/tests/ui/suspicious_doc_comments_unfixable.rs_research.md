# Research: sources/rust-clippy/tests/ui/suspicious_doc_comments_unfixable.rs

## Purpose
This Rust Clippy UI test exercises doc comments attached to expressions or statements instead of items. It enables or otherwise targets `clippy::empty_line_after_doc_comments`, `clippy::suspicious_doc_comments` and uses `sources/rust-clippy/tests/ui/suspicious_doc_comments_unfixable.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 20 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `pub fn foo() {}`; `fn main() {}`.
- Lint configuration references: `clippy::empty_line_after_doc_comments`, `clippy::suspicious_doc_comments`.

## Control Flow
- Execution or checking enters through `foo`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include outer doc comments (8); inner doc comments (6).
- Annotated lines use `//~` expectations near the triggering expressions; there are 2 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/suspicious_doc_comments_unfixable.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::empty_line_after_doc_comments`, `clippy::suspicious_doc_comments`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Changing spans or suggestions may accidentally make an intentionally unfixable case appear rustfixable.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 2 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- It is marked no-rustfix, so suggestions are intentionally absent, ambiguous, or not machine-applicable.
- Key top-of-file directives include `#![allow(unused, clippy::empty_line_after_doc_comments)]`; `#![warn(clippy::suspicious_doc_comments)]`; `//@no-rustfix`.

