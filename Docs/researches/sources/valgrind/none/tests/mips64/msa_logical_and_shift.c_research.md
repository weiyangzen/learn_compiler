# Research: sources/valgrind/none/tests/mips64/msa_logical_and_shift.c

## Purpose

`msa_logical_and_shift.c` is a Valgrind none-test for the MIPS SIMD Architecture logical, bit-manipulation, count, and shift instruction families. It drives real MSA instructions through inline assembly, stores the resulting vector register to memory, and prints deterministic before/after values for comparison with expected stdout.

The file is intentionally broad rather than algorithmic: it exercises many register numbers, operand aliases, element widths, immediate forms, and data patterns so Valgrind's MIPS64/MSA decoder and execution model can be checked against hardware or assembler behavior.

## Important APIs and Data Structures

- `data[32]` is the shared vector input corpus. Each adjacent pair of `unsigned long long` values represents one 128-bit MSA vector loaded by `ld.d`.
- `out[2]` is the 128-bit result buffer written by `st.d` after each instruction under test.
- `TEST_2R(instruction, offset, WD, WS)` covers two-register vector operations such as `nloc.*`, `nlzc.*`, and `pcnt.*`.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` covers three-register vector operations such as vector logical ops, mask-select ops, and register-controlled shift/bit operations.
- `TEST_BIT(instruction, offset, WD, WS, n)` covers bit-index immediate operations whose immediate selects a bit position inside each element.
- `TEST_I8(instruction, offset, WD, WS, imm)` covers byte-immediate logical and mask-select instructions such as `andi.b`, `ori.b`, `xori.b`, `bmzi.b`, `bmnzi.b`, and `bseli.b`.

## Control Flow

`main()` is guarded by `#if defined(__mips_msa)`. When MSA is available, it invokes hundreds of macro-expanded tests in a fixed order. When MSA is unavailable, it prints `This test requires MSA extension.` and exits successfully.

Each test macro follows the same inline-assembly pattern. It saves assembler state with `.set push`, disables reordering, moves the address of `data` into `$t0`, loads one or two 128-bit source vectors using `ld.d`, initializes the destination by loading then inverting it with `xori.b ... 0xff`, executes the target instruction, stores the destination vector through `out`, restores assembler state, and prints the instruction spelling plus the result and source operands.

The tested instruction inventory includes count operations (`nloc.*`, `nlzc.*`, `pcnt.*`), vector shifts (`sll.*`, `srl.*`, `sra.*`, rounded variants, and immediate variants), bit clear/set/negate/insert operations (`bclr*`, `bset*`, `bneg*`, `binsl*`, `binsr*`), byte-immediate logical operations, and vector logical/select operations (`and.v`, `or.v`, `xor.v`, `nor.v`, `bmz.v`, `bmnz.v`, `bsel.v`).

## Dependencies

The only C library dependency is `<stdio.h>` for `printf`. The functional dependency is much stronger: the compiler, assembler, and target must support MIPS64 with the MSA ASE, MSA vector registers named `w0` through `w31`, and instructions such as `ld.d`, `st.d`, and `xori.b`.

The macros depend on GNU C inline assembly string concatenation and MIPS register names such as `$t0`. They also rely on `__mips_msa` being defined by the toolchain when MSA instructions are legal.

## Integration Points

This file integrates with Valgrind's MIPS64 none-test suite as an executable test case. Its stdout format is the contract consumed by the corresponding expected-output files or generated baselines in the test harness. It also indirectly exercises Valgrind's MSA instruction decoder, register allocator/state tracking, lane-width semantics, immediate decoding, and vector memory load/store behavior.

The source is self-contained and does not call project-local helpers. Its integration boundary is the build system selecting it only for suitable MIPS/MSA configurations and the regression framework comparing its printed output.

## Risks

The inline assembly does not list the MSA `w*` registers as clobbers, so correctness depends on each macro storing the destination before the compiler can observe any stale assumptions and on the compiler not allocating conflicting vector state around the assembly block. The macros do list `memory`, which protects the `data` and `out` interactions.

The result order prints `out[1]` before `out[0]`; this is part of the expected text format and can be confused with host endianness or lane order when updating baselines. The destination is deliberately prefilled with inverted input to expose instructions that only update selected lanes or bits; removing that setup would weaken coverage. The file also assumes all offsets remain within the 256-byte `data` array and aligned for `ld.d`.

## Test and Build Signals

Primary build signal is successful compilation on a MIPS target where `__mips_msa` is defined. On non-MSA builds, the fallback message is expected and prevents illegal instruction assembly.

Runtime signals are stable stdout lines for every instruction invocation, no illegal-instruction traps on MSA hardware or under Valgrind, and agreement between printed output and the suite's expected stdout. Important regression signals include changes in vector result formatting, missing lines from macro expansion, assembler rejection of an instruction form, or Valgrind mismatches for immediate decoding and lane-width-specific shift behavior.
