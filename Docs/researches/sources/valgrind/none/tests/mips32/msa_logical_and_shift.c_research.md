# Research: sources/valgrind/none/tests/mips32/msa_logical_and_shift.c

## Purpose

This file is a standalone MIPS32 MSA instruction exerciser for logical, bit-manipulation, population/count, and shift operations. It emits deterministic textual results for many register/input combinations so Valgrind's MIPS32 MSA decoder and execution semantics can be compared against expected output. The body only runs when `__mips_msa` is defined; otherwise it reports that the MSA extension is required.

## Important APIs/Data Structures

- `data[32]` is the fixed 256-byte vector input corpus. Each test loads one 128-bit MSA vector from two adjacent 64-bit entries by byte offset.
- `out[2]` is the 128-bit result buffer written by `st.d` after each inline assembly instruction.
- `TEST_2R` handles two-register MSA operations such as `nloc.*`, `nlzc.*`, and `pcnt.*`.
- `TEST_3R` handles three-register vector operations such as `and.v`, `or.v`, `nor.v`, `xor.v`, `sll.*`, `srl.*`, `sra.*`, `srlr.*`, `srar.*`, `bset.*`, `bclr.*`, `bneg.*`, `binsl.*`, `binsr.*`, `bsel.v`, `bmz.v`, and `bmnz.v`.
- `TEST_BIT` handles register shift or bit-index operands where the bit count comes from an immediate-style macro argument.
- `TEST_I8` handles immediate byte forms including `andi.b`, `ori.b`, `nori.b`, `xori.b`, `slli.*`, `srli.*`, `srai.*`, `srlri.*`, `srari.*`, `bseti.*`, `bclri.*`, `bnegi.*`, `binsli.*`, `binsri.*`, `bseli.b`, `bmzi.b`, and `bmnzi.b`.

## Control Flow

`main` is a long, flat sequence of macro invocations guarded by `#if defined(__mips_msa)`. Each invocation loads a source vector into `WS`, preloads `WD` and inverts it with `xori.b` to reduce false positives from stale destination contents, optionally loads `WT`, executes the target instruction, stores `WD` to `out`, and prints the result plus source operands. The test covers 32 destination registers per instruction form, with varied offsets and register aliases to exercise register overlap cases.

## Dependencies

The only C header dependency is `<stdio.h>`. The functional dependencies are the MIPS assembler, MSA register names `w0` through `w31`, `ld.d`, `st.d`, and the specific MSA instructions under test. The code also assumes `$t0` is available as a scratch GPR and uses GCC-style inline assembly with `"memory"` clobbers.

## Integration Points

This source integrates with Valgrind's `none/tests/mips32` test suite as an executable test program. Its observable contract is stdout: instruction name, destination result, and source vector values. Build-system wrappers are expected to compile it only for a MIPS target with MSA support or accept the fallback message on non-MSA builds.

## Risks

The file is highly macro-generated and easy to break with a small formatting or operand-order change. It relies on MIPS-specific inline assembly constraints and hard-coded register names, so it is not portable to non-GCC-compatible assemblers. The destination preconditioning with `xori.b` is important for detecting partial writes; removing it can hide implementation defects. Output endianness and 64-bit word print order are part of the test signature and must stay stable.

## Test/Build Signals

Successful execution on an MSA-capable MIPS32 target produces thousands of lines of deterministic instruction output. On targets without `__mips_msa`, the program compiles to a simple message: `This test requires MSA extension.` Build failures usually indicate missing MSA assembler support, unsupported target flags, or an assembler that does not accept the MSA register syntax used in the inline assembly.
