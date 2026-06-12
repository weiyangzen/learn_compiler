# Research: sources/rust-clippy/tests/ui/track-diagnostics.rs

## Purpose
This Rust Clippy UI test exercises Clippy UI regression coverage for the `track-diagnostics` scenario. It enables or otherwise targets no explicit Clippy lint name in the source header; the file still participates in UI harness behavior and uses `sources/rust-clippy/tests/ui/track-diagnostics.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 14 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Local declarations that shape the fixture: `struct A;`; `struct B;`; `fn main() {}`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 2 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/track-diagnostics.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- Harness directives include //@compile-flags: -Z track-diagnostics, //@normalize-stderr-test: ".rs:\d+:\d+" -> ".rs:LL:CC", //@normalize-stderr-test: "/rustc-dev/[0-9a-f]+/" -> "".
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 2 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@compile-flags: -Z track-diagnostics; //@normalize-stderr-test: ".rs:\d+:\d+" -> ".rs:LL:CC"; //@normalize-stderr-test: "/rustc-dev/[0-9a-f]+/" -> "".
- Key top-of-file directives include `//@compile-flags: -Z track-diagnostics`; `//@normalize-stderr-test: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `//@normalize-stderr-test: "/rustc-dev/[0-9a-f]+/" -> ""`.

