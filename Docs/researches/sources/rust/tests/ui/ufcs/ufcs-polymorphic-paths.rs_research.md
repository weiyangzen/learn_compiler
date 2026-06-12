# Research: sources/rust/tests/ui/ufcs/ufcs-polymorphic-paths.rs

## Purpose

`sources/rust/tests/ui/ufcs/ufcs-polymorphic-paths.rs` is a rustc UI test focused on UFCS path resolution and explicit receiver handling. It provides positive run-pass coverage for the source pattern named by `ufcs-polymorphic-paths.rs`. The file-level comments state the scenario as: Free function.

## Important APIs/Data Structures

Important declared items are `struct XorShiftRng`, `impl Rng for XorShiftRng {}`, `trait Rng`, `trait Rand`, `fn rand`, `impl Rand for i32 { }`, `trait IntoCow`, `fn into_cow`, `fn into_cow`, `struct Newt`, plus 15 more. Imports and external crate hooks are `std::borrow::Cow`, `std::iter::FromIterator`, `std::ops::Add`, `std::option::IntoIter as OptionIter`, `XorShiftRng as DummyRng`. The source also exercises ``FnMut``, ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct XorShiftRng`, `impl Rng for XorShiftRng {}`, `trait Rng`, `trait Rand`, `fn rand`, `impl Rand for i32 { }`, plus 19 more. Runtime validation uses 3 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::borrow::Cow`, `std::iter::FromIterator`, `std::ops::Add`, `std::option::IntoIter as OptionIter`, `XorShiftRng as DummyRng`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/ufcs/ufcs-polymorphic-paths.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for UFCS path resolution and explicit receiver handling.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/ufcs/ufcs-polymorphic-paths.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
