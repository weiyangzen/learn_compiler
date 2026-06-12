# Research: sources/valgrind/none/tests/amd64/insn_sse3.def

## Purpose

This file defines SSE3 amd64 instruction cases for Valgrind. It focuses on horizontal add/subtract operations, duplicate/misaligned-load moves, and the x87 `fisttp` truncating store instructions introduced with SSE3.

## Important APIs/Data Structures

The file uses the local `.def` testcase syntax with XMM packed single/double operands, 128-bit and 64-bit memory operands, x87 stack operands (`st0`, `st1`), floating-point control-word setup (`fpucw[...]`), and memory destinations for integer stores (`m16`, `m32`, `m64`).

Instruction coverage includes `addsubpd`, `addsubps`, `haddpd`, `haddps`, `hsubpd`, `hsubps`, `lddqu`, `movddup`, `movshdup`, `movsldup`, and `fisttps`/`fisttpl`/`fisttpq`.

## Control Flow

The file has no branches. Each row initializes the described operands, executes one instruction, and compares the expected result. The `fisttp` rows deliberately repeat the same positive and negative inputs under multiple control-word rounding modes to verify that truncation ignores the ordinary rounding mode.

## Dependencies

The table depends on the `.def` generator's support for SSE3 XMM operations and x87 control-word/stack modeling. It also depends on assembler support for SSE3 and on a Valgrind execution path that can model both SIMD and x87 side effects.

## Integration Points

It integrates with the amd64 instruction-test suite as the SSE3-specific data source. The x87 `fisttp` cases connect the SIMD extension test file to the floating-point stack implementation, making this file relevant to both XMM and x87 translator paths.

## Risks

Horizontal operations are vulnerable to lane-order mistakes. Duplicate moves can fail if 64-bit versus 128-bit source widths are confused. The `fisttp` cases are sensitive to x87 stack popping, memory-store width, sign handling, and correct truncation independent of the configured rounding mode.

## Test/Build Signals

Expected stdout from the generated SSE3 test is the primary signal. Failures in `addsub`/`hadd`/`hsub` identify packed-lane arithmetic issues, while failures in `fisttp*` indicate x87 conversion, stack, or control-word handling regressions.
