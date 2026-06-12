# Research: sources/rust/tests/ui/delegation/explicit-paths-signature-pass.rs

## Purpose
This run-pass test checks that delegated function signatures preserve generics, receiver forms, tuple arguments, and cfg-stripped parameters correctly.

## Important APIs/Data Structures
`to_reuse::foo<'a>(#[cfg(false)] a: u8, _b: &'a S) -> u32` is delegated at module scope and inside a trait impl. `Trait` defines `foo`, boxed receiver `bar`, and static `baz`.

## Control Flow
`main()` calls the free delegated `foo`, method `s.foo()`, boxed receiver `bar`, and static `S::baz`.

## Dependencies
It uses `fn_delegation`, `Box<Self>` receivers, generic lifetimes, and `#[cfg(false)]` parameter stripping.

## Integration Points
The test targets signature synthesis for delegated functions and receiver/body adaptation.

## Risks
Removing the `cfg(false)` parameter would lose coverage for signature filtering.

## Test/Build Signals
Expected signal is run-pass with results `1`, `1`, `2`, and `4`.
