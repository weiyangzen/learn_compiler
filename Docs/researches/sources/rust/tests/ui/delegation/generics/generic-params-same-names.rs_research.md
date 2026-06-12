# Research: sources/rust/tests/ui/delegation/generics/generic-params-same-names.rs

## Purpose
This negative test ensures delegation handles generic parameter name shadowing errors without ICEs or lost diagnostics.

## Important APIs/Data Structures
`Trait<'a, 'b, 'c, A, B, C, const N>` defines method `foo<'a, 'b, 'c, A, B, C, const N>(&self)`, intentionally reusing every trait generic name.

## Control Flow
Compilation reports shadowing/name reuse errors on the method, and `reuse Trait::foo` participates in signature processing.

## Dependencies
It uses `fn_delegation`, lifetime/type/const generics, and name resolution diagnostics.

## Integration Points
The file tests delegation lowering in the presence of invalid generic parameter namespaces.

## Risks
Diagnostic wording or count may change if generic shadowing reporting is centralized.

## Test/Build Signals
Expected signal is compile failure for lifetime shadowing and duplicate generic parameter names.
