# Research: sources/rust/tests/ui/consts/const-pattern-irrefutable.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const pattern irrefutable`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const b` is declared in `pub const b: u8 = 2;`.
- `const d` is declared in `pub const d: (u8, u8) = (2, 1);`.
- `const a` is declared in `const a: u8 = 2;`.
- `struct S` is declared in `struct S {`.
- `const e` is declared in `const e: S = S {`.
- `fn main` is declared in `fn main() {`.
- `fn f` is declared in `fn f() {} // Check that the `NOTE`s still work with an item here (cf. issue #35115).`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- `use foo::b as c;`
- `use foo::d;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ dont-require-annotations: NOTE`; `#[derive(PartialEq)]`; `//~^ NOTE missing patterns are not covered because `b` is interpreted as a constant pattern, not a new variable`; `//~^ NOTE missing patterns are not covered because `d` is interpreted as a constant pattern, not a new variable`; `//~^ NOTE missing patterns are not covered because `a` is interpreted as a constant pattern, not a new variable`; `//~^ ERROR refutable pattern in local binding`; `//~| NOTE patterns `0_u8..=1_u8` and `3_u8..=u8::MAX` not covered`; `//~| HELP introduce a variable instead`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
