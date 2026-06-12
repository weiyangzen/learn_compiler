# Research: sources/rust-clippy/tests/ui/too_long_first_doc_paragraph-fix.rs

## Purpose
This Rust Clippy UI test exercises first doc-comment paragraphs that exceed Clippy style limits. It enables or otherwise targets `clippy::too_long_first_doc_paragraph` and uses `sources/rust-clippy/tests/ui/too_long_first_doc_paragraph-fix.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 9 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `pub struct Foo;`.
- Lint configuration references: `clippy::too_long_first_doc_paragraph`.

## Control Flow
- Execution or checking enters through top-level items, attributes, macros, or doctest snippets; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include outer doc comments (5).
- Annotated lines use `//~` expectations near the triggering expressions; there are 1 such marker(s).

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/too_long_first_doc_paragraph-fix.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::too_long_first_doc_paragraph`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 1 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::too_long_first_doc_paragraph)]`.

