# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/cmpsi.c

## Purpose
Implements H8/500 comparison helper routines for 32-bit and partial-size integer values.

## Important APIs/Data Structures
Exports `__cmpsi2`, `__ucmpsi2`, `__cmppsi2`, and `__ucmppsi2`. It uses unions splitting `long` values into signed/unsigned most-significant parts and low words.

## Control Flow
Each helper compares high/significant parts first and returns `0` for less-than, `2` for greater-than, and `1` for equality; partial-size variants ignore or reinterpret the upper byte as documented by union layout.

## Dependencies
Depends on H8/500 endianness/layout assumptions for unions and compiler expectations for comparison helper return codes.

## Integration Points
Used by compiler-generated code for comparisons that the H8/500 target cannot emit inline efficiently.

## Risks
Risks include strict-aliasing/union layout assumptions, signedness of high parts, and nonstandard return code convention.

## Test/Build Signals
Build with the H8/500 compiler and test helper calls against native C comparisons for signed, unsigned, equal, boundary, and negative values.
