# Research: sources/llvm-project/orc-rt/include/orc-rt/bit.h

## Purpose
Provides ORC-RT-local bit and endian utilities equivalent to the subset of C++20 `<bit>` needed by the runtime on older or constrained toolchains.

## Important APIs and Data Structures
Important APIs include `enum class endian`, `byteswap`, `countr_zero`, `countl_zero`, `popcount`, `has_single_bit`, and `bit_ceil`. It detects platform byte order through compiler and system macros.

## Control Flow
Compile-time platform checks choose native endian constants. Numeric helpers perform bit shifts and masks over unsigned integral types; `byteswap` reverses byte order by copying or shifting fixed-width values.

## Dependencies
Depends on integer limits/types, type traits, and platform endian headers guarded by preprocessor checks. It is consumed by serialization and endian helpers.

## Integration Points
`SimplePackedSerialization` uses endian conversion for stable wire encoding, and endian/bit unit tests validate behavior for representative values and rotations.

## Risks
Risks include incomplete platform macro coverage, undefined behavior on zero or unsupported widths if helper preconditions change, and divergence from standard `<bit>` semantics as compiler support evolves.

## Test and Build Signals
Build signals are successful compilation on Linux and Apple configurations. Test signals include `bit-test.cpp`, `EndianTest.cpp`, and SPS round trips that would fail if endian conversion changed.
