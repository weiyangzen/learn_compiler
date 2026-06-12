# Research: sources/llvm-project/orc-rt/unittests/bit-test.cpp

## Purpose
Tests ORC runtime bit utility functions and native endian detection.

## Important APIs/data structures
Uses `orc_rt::endian`, `byteswap`, `countl_zero`, `bit_width`, `has_single_bit`, `rotl`, and `rotr`. Compile-time macros derive whether the platform is big- or little-endian from `BYTE_ORDER`.

## Control flow
Endian tests compare `endian::native` against platform macros. Byte-swap tests load known byte sequences into 32-bit and 64-bit integers and compare swapped values. Counting, width, single-bit, and rotation tests cover zero values, limits, representative masks, positive and negative rotation counts, and several integer widths.

## Dependencies
Depends on `orc-rt/bit.h`, GoogleTest, and `<cstdint>`.

## Integration points
These utilities underpin portable serialization and bit arithmetic in ORC runtime code where standard library availability may be constrained.

## Risks
Macro-based endian detection can fail on unusual platforms. Signedness and integer promotion can affect smaller integer tests if templates are not constrained carefully.

## Test/build signals
Passing confirms portable bit operations match expected values on the build host's endian configuration.
