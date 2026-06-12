# Research: sources/rust/tests/ui/consts/assoc-const-elided-lifetime.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `assoc const elided lifetime`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct Foo` is declared in `struct Foo<'a> {`.
- `impl` block exercises trait/type behavior through `impl<'a> Foo<'a> {`.
- `const FOO` is declared in `const FOO: Foo<'_> = Foo { x: PhantomData::<&()> };`.
- `const BAR` is declared in `const BAR: &() = &();`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- `use std::marker::PhantomData;`
- uses macro invocation `release!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![deny(elided_lifetimes_in_associated_constant)]`; `//~^ ERROR `'_` cannot be used here`; `//~| WARN this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`; `//~^ ERROR `&` without an explicit lifetime name cannot be used here`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
