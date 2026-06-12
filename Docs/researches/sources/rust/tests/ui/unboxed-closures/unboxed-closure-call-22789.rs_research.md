# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closure-call-22789.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closure-call-22789.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive compile-pass coverage for a named regression for the source pattern named by `unboxed-closure-call-22789.rs`. The file-level comments state the scenario as: https://github.com/rust-lang/rust/issues/22789

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Nightly feature gates appear in crate attributes: `unboxed_closures, fn_traits`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closure-call-22789.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closure-call-22789.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
