# Research: sources/rust/tests/ui/delegation/generics/generic-params-defaults.rs

## Purpose
This negative test verifies delegation interacts correctly with disallowed defaults on method generic parameters.

## Important APIs/Data Structures
`Trait<'a, 'b, 'c, A = usize, B = u32, C = String, const N: usize = 123>` defines `foo<T = usize>(&self)`, where the method-level default is invalid.

## Control Flow
Compilation reports the method generic default error and warning; `reuse Trait::foo` ensures delegation also sees the signature.

## Dependencies
It uses `fn_delegation`, lifetime/type/const defaults on traits, and generic defaults on methods.

## Integration Points
The test covers validation order between generic parameter default checks and delegation lowering.

## Risks
If method generic defaults become fully accepted, the expected diagnostic would change.

## Test/Build Signals
Expected signal is compile failure for defaults on method generic parameters, with the phasing-out warning.
