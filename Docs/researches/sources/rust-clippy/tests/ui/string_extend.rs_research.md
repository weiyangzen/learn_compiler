# Research: sources/rust-clippy/tests/ui/string_extend.rs

## Purpose
This Rust Clippy UI test exercises extending `String` with string/char iterators and better APIs. It enables or otherwise targets no explicit Clippy lint name in the source header; the file still participates in UI harness behavior and uses `sources/rust-clippy/tests/ui/string_extend.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 37 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`.
- Frequent method-call surface: `.chars()` (8), `.extend()` (8), `.push_str()` (3), `.skip()` (2), `.iter()` (1).
- Local declarations that shape the fixture: `struct HasChars;`; `impl HasChars {`; `fn chars(self) -> std::str::Chars<'static> {`; `fn main() {`.

## Control Flow
- Execution or checking enters through `chars`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `chars` iteration (8).
- Annotated lines use `//~` expectations near the triggering expressions; there are 4 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/string_extend.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 4 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.

