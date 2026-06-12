# Research: sources/rust/tests/ui/union/projection-as-union-type.rs

## Purpose

`sources/rust/tests/ui/union/projection-as-union-type.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive compile-pass coverage for the source pattern named by `projection-as-union-type.rs`. The file-level comments state the scenario as: Ensures that we can use projections as union field's type.

## Important APIs/Data Structures

Important declared items are `trait Identity`, `type Identity`, `type Identity`, `type Foo`, `union Bar`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `union declarations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `trait Identity`, `type Identity`, `type Identity`, `type Foo`, `union Bar`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/projection-as-union-type.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/projection-as-union-type.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
