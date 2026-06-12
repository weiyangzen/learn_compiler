# Research: sources/rust/tests/ui/consts/bad-array-size-in-type-err.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `bad array size in type err`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct BadArraySize` is declared in `struct BadArraySize<const N: u8> {`.
- `fn main` is declared in `fn main() {`.
- `fn iter` is declared in `fn iter(val: BadArraySize::<2>) {`.
- `struct Blorb` is declared in `pub struct Blorb<const N: u16>([String; N]); //~ ERROR the constant `N` is not of type `usize``.
- `struct Wrap` is declared in `pub struct Wrap(Blorb<0>);`.
- `fn i` is declared in `pub const fn i(_: Wrap) {} //~ ERROR destructor of `Wrap` cannot be evaluated at compile-time`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR the constant `N` is not of type `usize``; `//~^ ERROR mismatched types`; `//~| ERROR the constant `2` is not of type `usize``; `//~^ ERROR the constant `2` is not of type `usize``; `//~| ERROR `[i32; 2]` is not an iterator`; `pub struct Blorb<const N: u16>([String; N]); //~ ERROR the constant `N` is not of type `usize``; `pub const fn i(_: Wrap) {} //~ ERROR destructor of `Wrap` cannot be evaluated at compile-time`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
