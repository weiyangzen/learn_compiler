# Research: sources/rust/tests/ui/unsized/unsize-coerce-multiple-adt-params.rs

## Purpose

`sources/rust/tests/ui/unsized/unsize-coerce-multiple-adt-params.rs` is a rustc UI test focused on DST, Sized bounds, unsizing, and unsized type diagnostics. It provides positive compile-pass coverage for the source pattern named by `unsize-coerce-multiple-adt-params.rs`. The file-level comments state the scenario as: Test that we can unsize several trait params in creative ways.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `trait Trait`, `type Assoc`, `struct Count`, `type Assoc`, `type Assoc`, `fn unsize`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Foo`, `trait Trait`, `type Assoc`, `struct Count`, `type Assoc`, `type Assoc`, plus 2 more. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized/unsize-coerce-multiple-adt-params.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for DST, Sized bounds, unsizing, and unsized type diagnostics.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized/unsize-coerce-multiple-adt-params.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
