# Research: sources/rust/tests/ui/typeck/remove-extra-argument.rs

## Purpose

`sources/rust/tests/ui/typeck/remove-extra-argument.rs` is a rustc UI test focused on type checking and diagnostic recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `remove-extra-argument.rs`. The file-level comments state the scenario as: Check that the HELP suggestion is `l(vec![])` instead of `l($crate::vec::Vec::new())`

## Important APIs/Data Structures

Important declared items are `fn l`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn l`, `fn main`. Inline `//~` annotations expect 2 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/remove-extra-argument.rs`. Compiletest reads the directives (`run-rustfix`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `run-rustfix`. Inline diagnostic markers: error=1, help=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/remove-extra-argument.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
