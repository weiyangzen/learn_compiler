# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-537-repr-packed-n.rs

## Purpose
validates explicit packed-N representation in generated structs.

## Important APIs/Data Structures
`AlignedToOne`, `AlignedToTwo`, `PackedToOne`, and `PackedToTwo` with `repr(C, packed)` or `repr(C, packed(2))`.

## Control Flow
no runtime flow; only data layout matters.

## Dependencies
uses primitive fields and Rust representation attributes.

## Integration Points
integrates C packing/alignment annotations into Rust ABI layout.

## Risks
risk is misrepresenting packed alignment, especially when fields would naturally require stronger alignment.

## Test/Build Signals
layout constants assert sizes, alignments, and offsets for each packed case.
