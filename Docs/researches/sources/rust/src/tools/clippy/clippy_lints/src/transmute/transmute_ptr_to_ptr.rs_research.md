# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_ptr_to_ptr.rs

## Purpose
Implements `TRANSMUTE_PTR_TO_PTR`, warning when a raw pointer is transmuted to another raw pointer and suggesting pointer casts.

## Important APIs/Data Structures
The helper receives `from_ty`, `to_ty`, an argument `Sugg`, and MSRV. It examines raw pointer pointee types and mutability, plus `TypeVisitableExt` for erased regions.

## Control Flow
For raw-pointer-to-raw-pointer transmutes, it emits a lint. If mutability matches, target pointee is sized, and MSRV supports `pointer::cast`, it suggests `.cast::<T>()`. If only constness changes and MSRV supports constness casts, it suggests `.cast_mut()` or `.cast_const()`. Otherwise it falls back to an `as` cast.

## Dependencies
Uses Clippy MSRV constants, suggestion builder APIs, rustc raw pointer types, sized checks, and diagnostics.

## Integration Points
Called from the transmute dispatcher after struct-field extraction, so single-field pointer wrappers may be treated like pointers.

## Risks
Erased regions and unsized pointees constrain safe suggestions. Applicability is `MaybeIncorrect` because pointer casts can have provenance/metadata subtleties.

## Test/Build Signals
Tests should cover same-mutability casts, constness-only casts, MSRV fallback, unsized pointees, erased regions, mutability combinations, and non-pointer transmutes.
