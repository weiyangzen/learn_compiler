# Research: sources/rust/tests/ui/const-generics/variant-discrimiant-no-generics.rs

## Purpose
This Rust UI test covers const generics behavior for `variant discrimiant no generics`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `enum Foo` is declared in `enum Foo<const N: isize> {`.
- `enum Owo` is declared in `enum Owo<const N: isize> {`.
- `enum Bar` is declared in `enum Bar<T> {`.
- `enum UwU` is declared in `enum UwU<'a> {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ revisions: full min`; `#![cfg_attr(full, feature(generic_const_exprs))]`; `#![cfg_attr(full, allow(incomplete_features))]`; `#[repr(isize)]`; `//~^ ERROR: generic parameters may not be used in enum discriminant values`; `Other(T), //~^ ERROR: generic parameters may not be used in enum discriminant values`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
