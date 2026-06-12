# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2566-cstr.rs

## Purpose
checks byte-string constant emission for a C string containing interior NUL bytes.

## Important APIs/Data Structures
constant `FOO: &[u8; 4] = b"a\0b\0"`.

## Control Flow
no control flow; the constant is evaluated at compile time.

## Dependencies
standalone, relying only on Rust byte-string syntax.

## Integration Points
integrates with bindgen constant generation for string-like C macros or variables.

## Risks
risk is changing representation to a shorter CStr-like view that would drop interior or trailing NUL bytes.

## Test/Build Signals
build signal is successful compilation of the exact `[u8; 4]` reference constant.
