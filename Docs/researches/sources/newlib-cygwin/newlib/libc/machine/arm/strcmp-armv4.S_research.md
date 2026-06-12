# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-armv4.S

## Purpose
Provides the baseline ARM-state `strcmp` implementation for older ARM targets, including ARMv4/ARMv4T-class cores where later DSP or Thumb-2 instructions are unavailable.

## Important APIs/Data Structures
Exports `strcmp` through the local `def_fn` macro. It names ABI argument/result registers (`r0`/`r1` input, `r0` result) and uses scratch registers for word data, a `0x01010101` zero-byte detector, and endian-aware `S2LO`/`S2HI` shifts supplied by the ARM assembly support headers.

## Control Flow
The routine first checks whether both strings share the same word alignment. Mutually aligned inputs are compared a word at a time after masking bytes before the logical start address; mismatched or NUL bytes break to a byte extraction epilogue. The unaligned path aligns `src1`, synthesizes shifted windows from `src2`, and then returns the signed unsigned-byte difference at the first mismatch or terminator.

## Dependencies
Depends on the ARM assembly macro environment, including `def_fn`, endian shift macros, `MSB`, and CFI directives understood by the assembler. It relies only on core ARM instructions and has a local `RETURN` macro for ARM/Thumb interworking compatibility.

## Integration Points
Selected by `strcmp.S` for ARM-state or older targets when faster architecture-specific files are not included. It implements the public libc `strcmp` symbol and must agree with newlib string semantics and the ARM procedure-call standard.

## Risks
The main risks are alignment masking correctness, page-boundary reads caused by word loads before/after the nominal pointer, endian-specific byte extraction, and preserving callee-saved `r4`. Any change to support macros can silently alter the mismatch byte calculation.

## Test/Build Signals
Build coverage comes from assembling this file for ARM configurations selected by `strcmp.S`. Runtime signals should include `strcmp` tests for equal strings, first-byte differences, embedded terminators, every byte alignment combination, and both endian modes where supported.
