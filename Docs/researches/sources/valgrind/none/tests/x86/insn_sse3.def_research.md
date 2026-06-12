# Research: sources/valgrind/none/tests/x86/insn_sse3.def

## Purpose

`insn_sse3.def` provides SSE3 and related x87 truncating-store instruction cases. It validates horizontal add/subtract, duplicated-load/shuffle operations, unaligned load support through `lddqu`, and `fisttp*` semantics that truncate regardless of the x87 rounding mode.

## Important APIs/Data Structures

The fixture line format uses `xmm.pd`, `xmm.ps`, `xmm.ud`, `m128`, `m64`, `fpucw[mask,value]`, `st0`, `st1`, and memory integer result types. Important mnemonics include `addsubpd`, `addsubps`, `haddpd`, `haddps`, `hsubpd`, `hsubps`, `lddqu`, `movddup`, `movshdup`, `movsldup`, `fisttps`, `fisttpl`, and `fisttpq`.

## Control Flow

There is no executable flow in the source. The generator should run each record as an isolated instruction test, with x87 control-word variants around `fisttp*` proving truncation semantics independent of the requested rounding mode.

## Dependencies

The file depends on SSE3-aware assembler support, x87 fixture support for `fpucw` and stack operands, and the Valgrind generator's ability to mix XMM and x87 records in one definition file.

## Integration Points

It integrates with Valgrind/VEX SSE3 decoding and x87 conversion handling. It also bridges the SSE and FPU fixtures by placing `fisttp*` tests next to SSE3 records, reflecting the instruction-set generation rather than only the register file used.

## Risks

Risks include horizontal lane-order mistakes, duplicated-lane selection errors, incorrect `lddqu` memory behavior, and accidentally honoring the x87 rounding mode for `fisttp*`. Large 64-bit integer conversion expected values also require exact parsing.

## Test/Build Signals

Useful signals are successful generated assembly with SSE3 support, stable horizontal add/subtract outputs, correct duplicate-lane results, and `fisttp*` outputs that remain truncating for all listed `fpucw` rounding-control values.
