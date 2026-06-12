# Research: sources/rust/tests/ui/union/union-const-eval.rs

## Purpose

`sources/rust/tests/ui/union/union-const-eval.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive compile-pass coverage for the source pattern named by `union-const-eval.rs`.

## Important APIs/Data Structures

Important declared items are `union U`, `const C`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `union declarations`, `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U`, `const C`, `fn main`. 2 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-const-eval.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-const-eval.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
