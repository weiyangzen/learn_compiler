# Research: sources/rust-clippy/tests/ui/too_long_first_doc_paragraph.rs

## Purpose
This Rust Clippy UI test exercises first doc-comment paragraphs that exceed Clippy style limits. It enables or otherwise targets `clippy::too_long_first_doc_paragraph` and uses `sources/rust-clippy/tests/ui/too_long_first_doc_paragraph.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 73 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `pub struct Bar;`; `impl Bar {}`; `pub enum Enum {`; `pub union Union {`; `pub union Union2 {`; `fn f() {}`; `pub fn issue_14274() {}`; `fn main() {`.
- Lint configuration references: `clippy::too_long_first_doc_paragraph`.

## Control Flow
- Execution or checking enters through `f`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include outer doc comments (25); inner doc comments (5).
- Annotated lines use `//~` expectations near the triggering expressions; there are 4 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/too_long_first_doc_paragraph.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::too_long_first_doc_paragraph`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Changing spans or suggestions may accidentally make an intentionally unfixable case appear rustfixable.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 4 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- It is marked no-rustfix, so suggestions are intentionally absent, ambiguous, or not machine-applicable.
- Key top-of-file directives include `//@no-rustfix`; `#![warn(clippy::too_long_first_doc_paragraph)]`.

