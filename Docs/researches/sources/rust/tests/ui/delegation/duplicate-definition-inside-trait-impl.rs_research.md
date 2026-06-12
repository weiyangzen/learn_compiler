# Research: sources/rust/tests/ui/delegation/duplicate-definition-inside-trait-impl.rs

## Purpose
This negative test verifies duplicate method definitions are detected when multiple `reuse` declarations inside a trait impl produce the same method name.

## Important APIs/Data Structures
`Trait` defines `foo`. Module `to_reuse` defines `foo(_: &S) -> u32`. The `impl Trait for S` delegates both `to_reuse::foo { self }` and `Trait::foo`.

## Control Flow
Compilation expands the first delegation, then detects the second generated `foo` as a duplicate and reports additional call/type mismatch diagnostics.

## Dependencies
It uses only `fn_delegation`.

## Integration Points
The file tests duplicate item checking after delegation lowering and how trait default methods interact with generated impl items.

## Risks
Diagnostic order may shift as delegation lowering evolves.

## Test/Build Signals
Expected signal is compile failure including duplicate definition for `foo`, missing argument, and mismatched type errors.
