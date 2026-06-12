# Research: sources/rust/tests/ui/const-generics/using-static-as-const-arg.rs

## Purpose
This Rust UI test covers const generics behavior for `using static as const arg`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `static STATIC` is declared in `pub static STATIC: u32 = 0;`.
- `struct Foo` is declared in `pub struct Foo<const N: u32>;`.
- `const FOO` is declared in `pub const FOO: Foo<{STATIC}> = Foo;`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- defines 1 static item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
