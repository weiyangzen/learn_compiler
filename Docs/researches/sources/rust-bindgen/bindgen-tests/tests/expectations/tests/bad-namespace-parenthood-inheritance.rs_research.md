# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bad-namespace-parenthood-inheritance.rs

## Purpose
This snapshot verifies bindgen behavior for inherited C++ types whose namespace ancestry can be misleading or malformed in Clang metadata.

## Important APIs/data structures
`std_char_traits` is a `#[repr(C)]` addressable struct with a manual zeroing `Default`. `__gnu_cxx_char_traits` is another addressable struct that represents a related or derived trait type.

## Control flow
There is no runtime control flow except generated zero-initializing defaults.

## Dependencies
The file depends on `MaybeUninit`, `write_bytes`, `assume_init`, and standard layout APIs.

## Integration points
It is a golden output for namespace qualification and inheritance handling in C++ standard-library-like declarations.

## Risks
Incorrect parent namespace reconstruction can produce invalid or semantically wrong Rust names. Inheritance edges must not cause generated modules or type paths to point to non-parents.

## Test/build signals
Compilation validates generated names and defaults. Layout assertions for the addressable types validate one-byte ABI placeholders where present.
