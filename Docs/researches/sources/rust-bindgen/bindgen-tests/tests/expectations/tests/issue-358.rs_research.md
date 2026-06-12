# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-358.rs

## Purpose
captures zero-sized/opaque generated structs with custom defaults.

## Important APIs/Data Structures
structs `JS_PersistentRooted` and `a`, each represented by an address byte and zeroed `Default`.

## Control Flow
`Default` uses `MaybeUninit` and `write_bytes`; no other control flow.

## Dependencies
depends on `std::mem` and `std::ptr`.

## Integration Points
integrates SpiderMonkey-style opaque C++ classes into Rust as byte-backed `repr(C)` placeholders.

## Risks
risk is assuming zero initialization is valid for opaque placeholders and losing ABI placeholder size.

## Test/Build Signals
layout assertions verify one-byte size/alignment for the generated placeholders.
