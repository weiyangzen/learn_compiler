# Research: sources/rust/tests/ui/delegation/generics/const-type-ice-154334.rs

## Purpose
This check-pass regression test verifies delegation handles an unsized `str` const parameter under the relevant generic const features.

## Important APIs/Data Structures
`Trait<'a, T, const N: str>` defines method `foo<'v, A, B>(&self)`. A module-level `reuse Trait::foo` delegates the method.

## Control Flow
There is no runtime code; compilation of the trait and delegated function is the signal.

## Dependencies
It enables `min_generic_const_args`, `adt_const_params`, `unsized_const_params`, and `fn_delegation`; it compiles as a library.

## Integration Points
The test covers delegation signature lowering for unusual const parameter types.

## Risks
Feature-gate changes around unsized const params may alter whether this remains check-pass.

## Test/Build Signals
Expected signal is successful library checking.
