# Research: sources/rust/tests/ui/consts/const-eval/dont_promote_unstable_const_fn.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `dont promote unstable const fn`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `staged_api, foo`.

## Important APIs/Data Structures
- `fn foo` is declared in `const fn foo() -> u32 { 42 }`.
- `fn meh` is declared in `fn meh() -> u32 { 42 }`.
- `fn bar` is declared in `const fn bar() -> u32 { foo() } //~ ERROR cannot use `#[feature(foo)]``.
- `fn a` is declared in `fn a() {`.
- `fn main` is declared in `fn main() {`.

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
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![feature(staged_api, foo)]`; `#[stable(feature = "rust1", since = "1.0.0")]`; `#[rustc_const_unstable(feature="foo", issue = "none")]`; `const fn bar() -> u32 { foo() } //~ ERROR cannot use `#[feature(foo)]``; `let _: &'static u32 = &foo(); //~ ERROR temporary value dropped while borrowed`; `let _: &'static u32 = &meh(); //~ ERROR temporary value dropped while borrowed`; `//~^ ERROR temporary value dropped while borrowed`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
