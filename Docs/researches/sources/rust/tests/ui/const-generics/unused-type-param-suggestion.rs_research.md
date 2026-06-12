# Research: sources/rust/tests/ui/const-generics/unused-type-param-suggestion.rs

## Purpose
This Rust UI test covers const generics behavior for `unused type param suggestion`. It is scoped to `sources/rust/tests/ui/const-generics` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct S` is declared in `struct S<N>;`.
- `struct T` is declared in `struct T<N: Copy>;`.
- `type A` is declared in `type A<N> = ();`.
- `type B` is declared in `type B<N: Copy> = ();`.
- `type C` is declared in `type C<N: Sized> = ();`.
- `type D` is declared in `type D<N: ?Sized> = ();`.

## Control Flow
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![crate_type="lib"]`; `//~^ ERROR type parameter `N` is never used`; `//~| HELP consider removing `N``; `//~| HELP if you intended `N` to be a const parameter`.
- Inline diagnostic annotations are part of the pass/fail signal.
