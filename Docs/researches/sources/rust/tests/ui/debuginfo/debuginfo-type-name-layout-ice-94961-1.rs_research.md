# Research: sources/rust/tests/ui/debuginfo/debuginfo-type-name-layout-ice-94961-1.rs

## Purpose
This build-fail regression test ensures rustc does not ICE while forming a debuginfo type name for a type whose layout computation fails. It covers issue 94961 for a tuple struct containing an impossibly large array.

## Important APIs/Data Structures
`Foo<T>` is a public tuple struct with `[T; usize::MAX]`. `foo()` asks for `std::mem::size_of::<Foo<u8>>()`, forcing layout and debuginfo naming.

## Control Flow
The crate is compiled as an `rlib`; `foo()` is typechecked and monomorphization/layout logic evaluates `Foo<u8>`.

## Dependencies
It depends on `std::mem::size_of` and the rustc debuginfo backend via `-C debuginfo=2`.

## Integration Points
The test links layout error reporting with debuginfo type-name generation. It verifies diagnostics are emitted rather than an internal compiler error.

## Risks
If layout checking or debuginfo name generation is reordered, this test may produce the same user error on a different span. The key invariant is no ICE.

## Test/Build Signals
Expected signal is build failure with an error that `[u8; usize::MAX]` is too large for the target architecture.
