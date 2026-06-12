# Research: sources/rust/tests/ui/delegation/generics/free-fn-to-trait-infer.rs

## Purpose
This negative test verifies placeholders are rejected in item signatures produced by delegating trait methods to free functions.

## Important APIs/Data Structures
`Trait<T>` defines generic method `foo<U>(&self, _: U, _: T)`. `u8` implements `Trait<T>`. Three `reuse` declarations use `_` in trait or self type positions.

## Control Flow
Compilation attempts to synthesize delegated functions and rejects `_` placeholders in item signatures.

## Dependencies
It uses `fn_delegation` and diagnostic deduplication.

## Integration Points
The test covers inference restrictions in delegation paths involving trait methods.

## Risks
If rustc later allows placeholders in these item signatures, this negative test would need redesign.

## Test/Build Signals
Expected signal is compile failure for `_` placeholders, including both placeholders in `<_ as Trait<_>>::foo`.
