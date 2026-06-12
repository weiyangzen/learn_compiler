# Research: sources/rust/library/coretests/tests/ffi.rs

## Purpose

Defines the FFI test module boundary.

## Important APIs and Data Structures

The only item is `mod cstr;`.

## Control Flow

There is no runtime flow in this shim; it loads C string tests from the sibling directory.

## Dependencies

Depends on `ffi/cstr.rs`.

## Integration Points

Included by the coretests test module tree as the FFI grouping module.

## Risks

Risk is limited to module path drift.

## Test and Build Signals

Build signal is successful resolution of the `cstr` submodule.
