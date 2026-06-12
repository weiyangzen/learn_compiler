# Research: sources/rust-clippy/tests/ui/seek_from_current.rs

## Purpose
This Rust Clippy UI test exercises seeking with `SeekFrom::Current(0)` versus the `stream_position()` API. It enables or otherwise targets `clippy::seek_from_current`, `clippy::msrv` and uses `sources/rust-clippy/tests/ui/seek_from_current.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 25 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Result`, `Seek`, `SeekFrom`, `File`.
- Frequent method-call surface: `.seek()` (4), `.write_all()` (2).
- Local declarations that shape the fixture: `fn _msrv_1_50() -> io::Result<()> {`; `fn _msrv_1_51() -> io::Result<()> {`; `fn main() {}`.
- Lint configuration references: `clippy::seek_from_current`, `clippy::msrv`.

## Control Flow
- Execution or checking enters through `_msrv_1_50`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include seek calls (4); `SeekFrom` variants (4).
- Annotated lines use `//~` expectations near the triggering expressions; there are 1 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::fs::File;` `use std::io::{self, Seek, SeekFrom, Write};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/seek_from_current.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::seek_from_current`, `clippy::msrv`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 1 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::seek_from_current)]`.

