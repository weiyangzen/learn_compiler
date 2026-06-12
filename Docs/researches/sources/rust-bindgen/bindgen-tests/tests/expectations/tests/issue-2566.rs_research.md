# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2566.rs

## Purpose
duplicates the core issue-2566 expectation for byte-string constants with embedded NULs.

## Important APIs/Data Structures
constant `FOO: &[u8; 4] = b"a\0b\0"`.

## Control Flow
no runtime path; compile-time constant emission is the subject.

## Dependencies
standalone Rust byte-string constant.

## Integration Points
used by the expectation suite to pin the non-CStr representation for this input variant.

## Risks
risk is accidental type or length changes in generated string constants.

## Test/Build Signals
successful compilation confirms the byte array length and literal contents.
