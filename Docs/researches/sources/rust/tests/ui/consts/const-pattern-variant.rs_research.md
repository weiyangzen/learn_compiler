# Research: sources/rust/tests/ui/consts/const-pattern-variant.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const pattern variant`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `enum Cake` is declared in `enum Cake {`.
- `const BOO` is declared in `const BOO: (Cake, Cake) = (Marmor, BlackForest);`.
- `const FOO` is declared in `const FOO: Cake = BOO.1;`.
- `fn foo` is declared in `const fn foo() -> Cake {`.
- `const WORKS` is declared in `const WORKS: Cake = Marmor;`.
- `const GOO` is declared in `const GOO: Cake = foo();`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 4 named const item(s).
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- `use Cake::*;`
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(unreachable_patterns)]`; `#[derive(PartialEq, Eq)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
