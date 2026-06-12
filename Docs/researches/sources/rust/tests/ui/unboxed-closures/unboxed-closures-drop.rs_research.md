# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-drop.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-drop.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-drop.rs`. The file-level comments state the scenario as: A battery of tests to ensure destructors of unboxed closure environments run at the right times.

## Important APIs/Data Structures

Important declared items are `static mut`, `fn drop_count`, `struct Droppable`, `impl Droppable`, `fn new`, `impl Drop for Droppable`, `fn drop`, `fn a`, `fn b`, `fn c`, plus 4 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``, ``FnMut``, `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `static mut`, `fn drop_count`, `struct Droppable`, `impl Droppable`, `fn new`, `impl Drop for Droppable`, plus 8 more. Runtime validation uses 15 assertion expression(s). 2 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-drop.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-drop.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
