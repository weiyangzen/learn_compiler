# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/strings_array.rs

## Purpose

String constants as byte arrays: UTF-8, interior-null, and non-UTF-8 C strings are emitted as byte-array constants. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes constants: `MY_STRING_UTF8`, `MY_STRING_INTERIOR_NULL`, `MY_STRING_NON_UTF8`.

## Control Flow

There is little runtime algorithmic flow: the file is primarily a generated ABI snapshot whose behavior is enforced by type definitions, constants, and compile-time layout checks.

## Dependencies

only Rust core/std language items required by the generated binding snapshot.

## Integration Points

Connects bindgen string-constant options to Rust constant forms used by downstream FFI callers.

## Risks

String constants deliberately cover interior-nul and non-UTF-8 bytes, so callers must not assume Rust `str` semantics.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
