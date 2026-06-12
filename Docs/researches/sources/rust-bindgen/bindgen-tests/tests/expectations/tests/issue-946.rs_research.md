# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-946.rs

## Purpose
checks aliasing of an empty C struct.

## Important APIs/Data Structures
empty `repr(C)` struct `foo` and type alias `bar = foo`.

## Control Flow
no runtime flow.

## Dependencies
standalone Rust type declarations.

## Integration Points
integrates C empty-record handling with Rust aliases.

## Risks
risk is invalid empty struct layout or losing alias identity.

## Test/Build Signals
successful compilation of `foo` and `bar` is the signal.
