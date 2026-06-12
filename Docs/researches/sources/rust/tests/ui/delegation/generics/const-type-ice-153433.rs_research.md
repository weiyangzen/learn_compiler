# Research: sources/rust/tests/ui/delegation/generics/const-type-ice-153433.rs

## Purpose
This negative regression test guards against an ICE when delegating a function whose const generic parameter has an invalid trait-object-like type.

## Important APIs/Data Structures
Inside `main`, nested function `foo<const N: dyn for<'a> Foo>() {}` references missing trait `Foo`, then `reuse foo as bar` delegates it.

## Control Flow
Compilation diagnoses the invalid const generic type before or during delegation lowering.

## Dependencies
It uses `fn_delegation`, const generics, higher-ranked lifetime syntax, and invalid name resolution.

## Integration Points
The test exercises delegation's handling of malformed const generic parameter types.

## Risks
If diagnostics stop reaching the `reuse` path, the original ICE coverage may be weakened.

## Test/Build Signals
Expected signal is compile failure for missing trait `Foo`, not an internal compiler error.
