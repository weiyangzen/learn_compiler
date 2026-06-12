# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-816.rs

## Purpose
stress-tests generation for a struct with many one-bit capability fields.

## Important APIs/Data Structures
`__BindgenBitfieldUnit<Storage>`, struct `capabilities`, and a long sequence of `bit_1` through later single-bit accessors with raw setter/getter variants.

## Control Flow
each accessor reads or writes one bit in a 16-byte storage array using const offsets and endian-aware helper code.

## Dependencies
depends on `c_uint`, core pointer operations, and bindgen's generic bitfield helper.

## Integration Points
integrates large bitfield accessor generation with layout checks for compact C capability flags.

## Risks
risk is accessor offset drift, repeated generated-name collisions, endian mistakes, and unsafe raw pointer mutation.

## Test/Build Signals
layout constants assert size 16 and alignment 4; compilation of all generated accessors is the main signal.
