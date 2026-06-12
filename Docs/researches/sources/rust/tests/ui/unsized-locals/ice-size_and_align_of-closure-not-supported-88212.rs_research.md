# Research: sources/rust/tests/ui/unsized-locals/ice-size_and_align_of-closure-not-supported-88212.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/ice-size_and_align_of-closure-not-supported-88212.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides negative diagnostic coverage for a named regression for the source pattern named by `ice-size_and_align_of-closure-not-supported-88212.rs`. The file-level comments state the scenario as: ICE size_and_align_of::<[closure@test.rs:15:5: 17:7]> not supported #88212 issue: rust-lang/rust#88212

## Important APIs/Data Structures

Important declared items are `trait Example`, `struct Foo`, `impl Example for Foo {}`, `fn example`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `trait objects`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Example`, `struct Foo`, `impl Example for Foo {}`, `fn example`, `fn main`. Inline `//~` annotations expect 2 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/ice-size_and_align_of-closure-not-supported-88212.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=2. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/ice-size_and_align_of-closure-not-supported-88212.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
