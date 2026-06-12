# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sparcv7/urem.S

## Purpose
Provides the compiler/runtime helper for unsigned remainder on sparcv7, using a software arithmetic sequence for processors lacking full v8 integer multiply/divide instructions.

## Important APIs/Data Structures
Symbols: `.urem`.

## Control Flow
Inputs arrive in `%o0`/`%o1`; the helper normalizes signs or high bits, checks divide-by-zero traps for division/remainder, iteratively develops quotient or product bits, and returns the ABI-mandated result registers.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Integrated as compiler support routines for arithmetic operations that GCC may emit calls to when the selected SPARC ISA lacks direct instruction support or needs ABI helper symbols.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Arithmetic helpers must preserve exact GCC helper ABI behavior for division by zero, overflow, sign handling, and result registers.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Arithmetic tests should cover zero divisors, signed edge cases, high-bit operands, and compiler-generated helper calls.
