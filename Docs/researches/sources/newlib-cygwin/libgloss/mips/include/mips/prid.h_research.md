# Research: sources/newlib-cygwin/libgloss/mips/include/mips/prid.h

## Purpose
Defines masks and known values for decoding the MIPS CP0 Processor Revision ID register.

## Important APIs/Data Structures
Provides field masks and shifts for company, processor, and revision IDs, plus named company/processor constants used to identify MIPS implementations.

## Control Flow
There is no runtime flow; it is a table of preprocessor constants used after reading CP0 PRId.

## Dependencies
No includes are required. Consumers usually pair it with `mips32_getprid()` from `m32c0.h`.

## Integration Points
Used by CPU-detection, cache/TLB workaround, and board initialization code that branches on implementation or revision.

## Risks
Processor ID tables age quickly; unrecognized newer CPUs may need fallback handling. Masks must be applied correctly before comparing implementation-specific values.

## Test/Build Signals
Compile-time use is straightforward. Runtime validation is comparing decoded PRId fields on supported boards/simulators against expected CPU identities.
