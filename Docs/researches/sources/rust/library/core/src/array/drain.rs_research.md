# Research: sources/rust/library/core/src/array/drain.rs

## Purpose
This file implements an internal const-capable draining adapter for array mapping/try-mapping. It acts as a guard that owns remaining array elements and drops unprocessed values if mapping stops early or panics.

## Important APIs/Data Structures
`Drain<'l, 'f, T, F>` stores a `NonNull<T>` pointer, `end_or_len`, a mutable mapping closure, and a lifetime marker. `Drain::new` builds the guard from `&mut ManuallyDrop<[T; N]>`. `Drain` implements const `FnOnce` and `FnMut` for indexed calls, plus const `Drop`.

## Control Flow
For non-ZSTs, each `call_mut` reads the current element, advances the pointer before invoking the closure, and returns the mapped value. For ZSTs, `end_or_len` stores the remaining length as an address-like value and `conjure_zst` supplies values. `Drop` reconstructs the remaining slice and drops it in place.

## Dependencies
It depends on marker traits, `ManuallyDrop`, `SizedTypeProperties`, `conjure_zst`, `transmute`, and raw pointer helpers including `NonNull`, `drop_in_place`, `from_raw_parts_mut`, and `without_provenance_mut`.

## Integration Points
This is used by array try-map internals where const evaluation needs a callable fake iterator and panic/drop safety.

## Risks
`Drain::new` is unsafe and must be called exactly with the intended number of subsequent calls; over-calling or separately dropping the array is UB. ZST handling uses pointer/integer transmute in const contexts.

## Test/Build Signals
No local tests are present. Signals come from `array_try_map` tests, const-eval tests, panic/drop behavior tests, and Miri-style pointer provenance checks.
