# Research: sources/rust/compiler/rustc_data_structures/src/small_c_str.rs

## Purpose
`SmallCStr` is a small-vector-backed C string type optimized for short strings while preserving `CStr` validation and access.

## Important APIs/Data Structures
The type stores `SmallVec<[u8; 36]>`. Constructors are `new`, which appends a trailing NUL, and `new_with_nul`, which expects one already. It exposes `as_c_str`, `len_with_nul`, `spilled`, `Deref<Target = CStr>`, `FromIterator<&str>`, and `From<&CStr>`.

## Control Flow
`new` uses an inline fixed buffer when `s.len() < 36`, otherwise allocates a vector. Both constructors validate via `CStr::from_bytes_with_nul` before storing. `as_c_str` can then use the unchecked conversion.

## Dependencies
The module depends on `std::ffi`, `Deref`, and `smallvec`.

## Integration Points
It is useful at FFI boundaries where compiler code needs temporary C strings without heap allocation for common short cases.

## Risks
Inputs containing interior NUL bytes or missing/excess terminal NULs panic. The inline threshold is based on byte length including the trailing NUL capacity behavior.

## Test/Build Signals
Tests cover short, empty, long/spilled, interior-NUL panic, and conversion from C string literals.
