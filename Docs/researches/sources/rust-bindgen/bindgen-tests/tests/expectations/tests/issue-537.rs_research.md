# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-537.rs

## Purpose
checks packed struct generation for several alignment cases.

## Important APIs/Data Structures
`AlignedToOne`, `AlignedToTwo`, `PackedToOne`, and `PackedToTwo`.

## Control Flow
pure declaration snapshot with no runtime behavior.

## Dependencies
depends only on Rust `repr(C, packed)` and primitive fields.

## Integration Points
pins bindgen's translation of C packed attributes in expectation tests.

## Risks
risk is invalid offset/alignment if packed attributes are changed or omitted.

## Test/Build Signals
compile-time layout constants provide size, alignment, and offset signals.
