# Research: sources/rust/tests/ui/consts/const-extern-fn/issue-68062-const-extern-fns-dont-need-fn-specifier.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `issue 68062 const extern fns dont need fn specifier`. It is scoped to `sources/rust/tests/ui/consts/const-extern-fn` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {}`.
- `fn container` is declared in `fn container() {`.
- `const extern` is declared in `const extern "Rust" PUT_ANYTHING_YOU_WANT_HERE bug() -> usize { 1 }`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `#[cfg(false)]`; `//~^ ERROR expected `fn``.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
