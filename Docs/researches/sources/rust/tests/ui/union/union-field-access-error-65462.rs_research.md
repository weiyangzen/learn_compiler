# Research: sources/rust/tests/ui/union/union-field-access-error-65462.rs

## Purpose

`sources/rust/tests/ui/union/union-field-access-error-65462.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive compile-pass coverage for a named regression for the source pattern named by `union-field-access-error-65462.rs`. The file-level comments state the scenario as: https://github.com/rust-lang/rust/issues/65462

## Important APIs/Data Structures

Important declared items are `enum Empty`, `enum Enum`, `fn foobar`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `enum Empty`, `enum Enum`, `fn foobar`, `fn main`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-field-access-error-65462.rs`. Compiletest reads the directives (`build-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `build-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-field-access-error-65462.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
