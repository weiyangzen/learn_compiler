# Research: sources/rust/compiler/rustc_data_structures/src/small_c_str/tests.rs

## Purpose
The tests validate `SmallCStr` construction, inline versus spilled storage, invalid input rejection, and conversion from `CStr`.

## Important APIs/Data Structures
The file exercises `SmallCStr::new`, `SmallCStr::from(&CStr)`, `len_with_nul`, `as_c_str`, and `spilled`.

## Control Flow
Short and empty strings compare against `CString` references and should not spill. A long string should spill. `internal_nul` expects a panic. `from_cstr` converts the `c"foo"` literal and checks length and C string equality.

## Dependencies
The tests import all parent module items and standard FFI APIs already used there.

## Integration Points
These tests support FFI-facing compiler code by ensuring `SmallCStr` preserves standard `CStr` semantics.

## Risks
Boundary length exactly at the inline size is not tested. `new_with_nul` and `FromIterator<&str>` are not directly covered.

## Test/Build Signals
The `spilled` assertions verify that the 36-byte inline buffer behaves as expected for representative sizes.
