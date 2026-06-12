# Research: sources/rust/tests/ui/unresolved/unresolved-import.rs

## Purpose

`sources/rust/tests/ui/unresolved/unresolved-import.rs` is a rustc UI test focused on name resolution failure diagnostics and import recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `unresolved-import.rs`.

## Important APIs/Data Structures

Important declared items are `mod bar`, `struct Bar`, `mod food`, `mod zug`, `mod baz`, `struct Foobar`, `mod m`, `enum MyEnum`, `mod items`, `enum Enum`, plus 2 more. Imports and external crate hooks are `foo::bar`, `bar::Baz as x`, `food::baz`, `food::{beens as Foo}`, `self::zug::baz::{self as bag, Foobar as beans}`, `MyEnum::*`, `Enum::*`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `mod bar`, `struct Bar`, `mod food`, `mod zug`, `mod baz`, `struct Foobar`, plus 6 more. Inline `//~` annotations expect 24 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition:2015`. Source-level dependencies include `foo::bar`, `bar::Baz as x`, `food::baz`, `food::{beens as Foo}`, `self::zug::baz::{self as bag, Foobar as beans}`, `MyEnum::*`, `Enum::*`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unresolved/unresolved-import.rs`. Compiletest reads the directives (`edition:2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for name resolution failure diagnostics and import recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `edition:2015`. Inline diagnostic markers: error=6, help=6, note=6, suggestion=6. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unresolved/unresolved-import.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
