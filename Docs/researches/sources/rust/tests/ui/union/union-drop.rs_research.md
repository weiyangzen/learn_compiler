# Research: sources/rust/tests/ui/union/union-drop.rs

## Purpose

`sources/rust/tests/ui/union/union-drop.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive run-pass coverage for the source pattern named by `union-drop.rs`. The file-level comments state the scenario as: FIXME(static_mut_refs): this could use an atomic

## Important APIs/Data Structures

Important declared items are `struct S`, `union U`, `union W`, `union Y`, `impl Drop for U`, `fn drop`, `impl Drop for W`, `fn drop`, `static mut`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `union declarations`, `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct S`, `union U`, `union W`, `union Y`, `impl Drop for U`, `fn drop`, plus 4 more. Runtime validation uses 5 assertion expression(s). 3 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-drop.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-drop.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
