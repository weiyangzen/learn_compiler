# Research: sources/rust/tests/ui/delegation/generics/const-type-ice-153499.rs

## Purpose
This negative regression test ensures delegation does not ICE when a trait has an invalid function-pointer const generic parameter type.

## Important APIs/Data Structures
`Trait<'a, T, const F: fn(&CStr) -> usize>` references missing `CStr` and uses a forbidden function-pointer const parameter. It defines generic method `foo`; module-level `reuse Trait::foo` triggers delegation.

## Control Flow
Compilation validates the trait and delegated method signature, producing errors on both the trait definition and reuse.

## Dependencies
It uses `fn_delegation`, const generics, function pointer types, and trait methods.

## Integration Points
The test connects generic const parameter validation with delegation signature synthesis.

## Risks
If function pointer const params become supported, only the missing `CStr` portion may remain relevant.

## Test/Build Signals
Expected signal is compile failure for missing `CStr` and forbidden function pointer const generic parameters, with no ICE.
