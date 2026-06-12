# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_ptr_to_ptr.rs

## Purpose
Implements the helper for `TRANSMUTE_PTR_TO_PTR`. It replaces raw pointer-to-pointer transmutes with pointer casts or pointer cast methods.

## Important APIs/Data Structures
The exported `check` receives source/destination types, an argument `Sugg`, and `Msrv`. It matches `ty::RawPtr` on both sides and inspects pointee types and mutability.

## Control Flow
For raw-pointer pairs, it emits `TRANSMUTE_PTR_TO_PTR`. If mutability is unchanged, the target pointee is sized, and MSRV supports pointer `cast`, it suggests `.cast::<T>()`. If only constness changes and MSRV supports `cast_mut`/`cast_const`, it suggests that method. Otherwise it falls back to an `as` cast to the destination type.

## Dependencies
It depends on rustc raw pointer type metadata, sizedness checks, erased-region detection, Clippy MSRV constants, and `Sugg` cast formatting.

## Integration Points
The parent transmute pass may pass a suggestion derived from a single-field struct field rather than the raw original expression, improving fixes for wrapper structs.

## Risks
Pointer metadata, unsized pointees, mutability changes, and erased regions constrain which suggestion is valid. Suggestions are `MaybeIncorrect` because pointer casts remain unsafe-sensitive.

## Test/Build Signals
No inline tests are present. UI tests should cover `.cast`, `.cast_mut`, `.cast_const`, `as` fallback, unsized targets, mutability combinations, MSRV gates, and wrapper-field extraction.
