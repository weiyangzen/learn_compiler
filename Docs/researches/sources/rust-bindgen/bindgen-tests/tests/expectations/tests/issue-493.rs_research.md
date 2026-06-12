# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-493.rs

## Purpose
captures a reduced C++ `basic_string` representation with nested unions, enums, type aliases, and defaults.

## Important APIs/Data Structures
`__BindgenUnionField<T>`, `basic_string`, aliases for size/value/pointer, nested `basic_string___long`, `___short`, `___ulx`, `___raw`, and `___rep` structures/unions.

## Control Flow
defaults zero-initialize nested structs/unions; otherwise the file is structural ABI data.

## Dependencies
depends on `std::marker::PhantomData`, `MaybeUninit`, C char/ulonglong aliases, and union layout support.

## Integration Points
integrates bindgen's handling of libc++-style string internals and anonymous unions.

## Risks
risks include union field modeling, alignment of opaque/anonymous members, defaulting invalid union states, and ABI drift across C++ standard libraries.

## Test/Build Signals
compilation plus generated layout checks for each nested representation are the key signals.
