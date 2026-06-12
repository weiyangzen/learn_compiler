# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-834.rs

## Purpose
validates opaque one-byte placeholder struct emission.

## Important APIs/Data Structures
struct `U { _address: u8 }` with `repr(C)` and standard derives.

## Control Flow
no runtime control flow; the struct is an ABI placeholder.

## Dependencies
depends only on primitive `u8` and standard layout/derive support.

## Integration Points
integrates opaque or otherwise unmodelled C/C++ type handling into expectation tests.

## Risks
risk is changing placeholder size/alignment or deriving traits inconsistently.

## Test/Build Signals
layout constants assert size 1 and alignment 1.
