# Research: sources/valgrind/none/tests/x86/insn_mmxext.def

## Purpose

`insn_mmxext.def` adds MMX extension instruction coverage on top of the baseline MMX fixture. It targets instructions associated with extended MMX/SSE integer support, including non-temporal stores, averages, min/max, word extraction/insertion, masks, high unsigned multiply, SAD, shuffle, and `sfence`.

## Important APIs/Data Structures

Records use the same typed fixture language as the other `.def` files: `mm`, `m64`, `r32`, `imm8`, and vector lane types. Important mnemonics include `movntq`, `pavgb`, `pavgw`, `pextrw`, `pinsrw`, `pmaxsw`, `pmaxub`, `pminsw`, `pminub`, `pmovmskb`, `pmulhuw`, `psadbw`, `pshufw`, and `sfence`.

## Control Flow

The file has no local control flow. A generator should emit one instruction per record, initialize the declared source and destination operands, and compare the result lane values or memory contents. `sfence` is a no-result ordering instruction case.

## Dependencies

It depends on the instruction-test generator, assembler support for MMX extension mnemonics, and CPU/Valgrind feature handling for these instructions. The source itself has no includes or function definitions.

## Integration Points

The file integrates with Valgrind's decoder paths for MMX extension opcodes and with expected-output tests that distinguish plain MMX from later extension behavior. It also overlaps conceptually with the SSE fixture because some operations exist in both MMX and XMM encodings.

## Risks

The main risks are feature gating on hosts without the relevant instruction set, lane-order mistakes in `pshufw` and `pmovmskb`, and non-temporal store modeling that is functionally equivalent but may differ in memory-order assumptions.

## Test/Build Signals

Good signals are successful generated assembly, deterministic packed results for average/min/max/SAD cases, correct scalar extraction/insertion outputs, and no unexpected failure for `sfence` under Valgrind.
