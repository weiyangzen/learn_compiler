# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1995.rs

## Purpose
captures macro/attribute preservation around a generated constant and struct.

## Important APIs/Data Structures
constant `FOO`, struct `Bar { a: c_int }`, and allow attributes that keep generated names warning-free.

## Control Flow
no executable control flow; the file is a direct declaration snapshot.

## Dependencies
depends on `std::os::raw::c_int` for C integer fidelity.

## Integration Points
used by expectation tests to ensure a C macro/constant and adjacent struct produce stable Rust items.

## Risks
risk is mostly semantic drift in constant typing or losing allow attributes needed for generated identifiers.

## Test/Build Signals
the build signal is compilation of `FOO` as `c_int` and `Bar` as a `repr(C)` one-field struct.
