# Research: sources/rust/tests/ui/consts/const-promoted-opaque.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const promoted opaque`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `type_alias_impl_trait`.

## Important APIs/Data Structures
- `type Foo` is declared in `pub type Foo = impl Sized;`.
- `fn foo` is declared in `const fn foo() -> Foo {`.
- `fn foo` is declared in `const fn foo() -> Foo {}`.
- `const FOO` is declared in `const FOO: Foo = foo();`.
- `const BAR` is declared in `const BAR: () = {`.
- `const BAZ` is declared in `const BAZ: &Foo = &FOO;`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 3 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@revisions: string unit atomic`; `#![feature(type_alias_impl_trait)]`; `#[cfg(string)]`; `#[define_opaque(Foo)]`; `#[cfg(atomic)]`; `#[cfg(unit)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
