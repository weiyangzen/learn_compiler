# Research: sources/nasm/test/time.asm

## Purpose
Manual/nonconstant preprocessor macro probe for date and time built-ins.

## Important APIs/Data Structures
Uses __DATE__, __TIME__, __UTC_DATE__, __UTC_TIME__, numeric date/time macros, __POSIX_TIME__, DB, DD, and ALIGN.

## Control Flow
Assembly emits textual date/time strings followed by numeric macro values.

## Dependencies
Depends on NASM clock/reproducibility behavior.

## Integration Points
Comment notes it is not automatically testable because values vary by time.

## Risks
Nondeterminism makes this unsuitable for byte-for-byte CI unless NASMENV or reproducible mode fixes timestamps.

## Test/Build Signals
Manual build signal is successful assembly and plausible timestamp fields.
