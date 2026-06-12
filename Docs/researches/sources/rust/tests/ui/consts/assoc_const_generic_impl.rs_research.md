# Research: sources/rust/tests/ui/consts/assoc_const_generic_impl.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `assoc const generic impl`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `trait ZeroSized` is declared in `trait ZeroSized: Sized {`.
- `const I_AM_ZERO_SIZED` is declared in `const I_AM_ZERO_SIZED: ();`.
- `fn requires_zero_size` is declared in `fn requires_zero_size(self);`.
- `impl` block exercises trait/type behavior through `impl<T: Sized> ZeroSized for T {`.
- `const I_AM_ZERO_SIZED` is declared in `const I_AM_ZERO_SIZED: () = [()][std::mem::size_of::<Self>()]; //~ ERROR index out of bounds: the length is 1 but the index is 4`.
- `fn requires_zero_size` is declared in `fn requires_zero_size(self) {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-fail`; `const I_AM_ZERO_SIZED: () = [()][std::mem::size_of::<Self>()]; //~ ERROR index out of bounds: the length is 1 but the index is 4`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
