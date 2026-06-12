# Research: sources/rust/tests/ui/const-generics/wrong-normalization.rs

## Purpose
This Rust UI test covers const generics behavior for `wrong normalization`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `trait Identity` is declared in `pub trait Identity {`.
- `type Identity` is declared in `type Identity: ?Sized;`.
- `impl` block exercises trait/type behavior through `impl<T: ?Sized> Identity for T {`.
- `type Identity` is declared in `type Identity = Self;`.
- `struct I8` is declared in `pub struct I8<const F: i8>;`.
- `impl` block exercises trait/type behavior through `impl <I8<{i8::MIN}> as Identity>::Identity {`.
- `fn foo` is declared in `pub fn foo(&self) {}`.

## Control Flow
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![crate_type = "lib"]`; `//~^ ERROR no nominal type found for inherent implementation`.
- Inline diagnostic annotations are part of the pass/fail signal.
