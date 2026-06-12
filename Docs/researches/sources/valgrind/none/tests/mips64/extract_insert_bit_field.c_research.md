# Research: sources/valgrind/none/tests/mips64/extract_insert_bit_field.c

## Purpose
This file is a large MIPS64 Release 2 bit-field instruction sweep. It tests insert and extract instructions over many positions, sizes, and source patterns so Valgrind can validate bit slicing and insertion semantics.

## Important APIs/Data Structures
The single macro `TESTINST` drives every case. It loads two C inputs into `$t0` and `$t1`, executes the named instruction with immediate `pos` and `size`, moves `$t0` back to C, and prints the instruction, inputs, output, position, and size. `main()` contains explicit cases for 32-bit forms `ins` and `ext`, then 64-bit forms including `dext`, `dextm`, `dextu`, `dins`, `dinsm`, and `dinsu`. Input values include zero, all-ones, `0x98765432`, sign-heavy 64-bit patterns, and additional targeted edge cases.

## Control Flow
The body is compiled only when `__mips == 64` and `__mips_isa_rev >= 2`. Execution is a linear sequence: print a section header, run many `TESTINST` expansions for that instruction family, move to the next family, and finally print that the test is for MIPS64R2 instructions. There are no loops; the exhaustive coverage is written out explicitly.

## Dependencies
The file includes `<stdio.h>` and depends on a MIPS64R2-capable assembler. It relies on named temporary registers `$t0` and `$t1`, immediate-field validity rules for each instruction family, and compiler support for 64-bit integer constants.

## Integration Points
This test integrates with Valgrind's MIPS64R2 decoder and IR lowering for bit-field operations. Its stdout records enough input context to diagnose whether a regression is in mask construction, source extraction, destination clearing, sign/zero extension, or high-half immediate handling.

## Risks
The file is intentionally verbose and hand-expanded; edits can easily introduce a wrong immediate combination or expected-output churn. The same macro operand arrangement is used for both extract and insert families, so instruction-specific semantics must be understood before modifying cases. On non-MIPS64R2 targets the body is skipped.

## Test/Build Signals
Build success requires MIPS64R2 instruction support. Runtime success is a complete deterministic stdout stream with headers for each instruction family and no assembler/runtime traps. I did not run it locally because the current environment is not a MIPS64R2 runtime.
