# Research: sources/llvm-project/orc-rt/unittests/EndianTest.cpp

## Purpose
Tests endian read/write helpers over rotated and shifted integer values.

## Important APIs and Data Structures
Uses `Endian.h`, `bit.h`, templated helper functions for endian read/write, and `endian` values.

## Control Flow
The test generates varied integer patterns, writes them in little and big endian, reads them back, and verifies round-trip correctness across sizes.

## Dependencies
Depends on ORC-RT endian/bit utilities, GoogleTest, algorithms, and numeric limits.

## Integration Points
Protects SPS and other binary encoding code that relies on stable endian conversion.

## Risks
Risks include platform byte-order detection bugs and helper behavior that only fails for certain bit patterns or integer widths.

## Test and Build Signals
Signals are passing `EndianTest.ReadWrite` across supported host architectures.
