# Research: sources/valgrind/none/tests/amd64/insn_sse.def

## Purpose

This file defines a data-driven amd64 SSE regression suite for Valgrind. It covers scalar and packed single-precision floating-point operations, selected MMX/SSE integer operations introduced with SSE, moves, comparisons, conversions, shuffles, reciprocal/square-root approximations, and fence behavior.

## Important APIs/Data Structures

The interface is the instruction-definition table syntax used by the local test generator. Operand descriptors include XMM vectors (`xmm.ps`, `xmm.uq`), MMX values, memory forms (`m128`, `m64`, `m32`), integer registers, immediates, and flag expectations such as `rflags[old,new]`.

Important instruction groups include packed/scalar arithmetic (`addps`, `addss`, `subps`, `mulss`, `divps`), comparisons and flag-setting (`cmp*ps`, `cmp*ss`, `comiss`, `ucomiss`), conversions (`cvt*`, `cvtt*`), moves (`movaps`, `movups`, `movhps`, `movlps`, `movss`, `movntps`, `movntq`), shuffles/unpacks, min/max, approximate reciprocal/sqrt instructions, and SSE integer helpers such as `pavgb`, `pextrw`, `pinsrw`, and `psadbw`.

## Control Flow

The file has no internal branches. Each row is a separate testcase consumed by the generator. Many instructions appear as register-source and memory-source pairs, and scalar operations intentionally preserve upper lanes in the expected result to catch incorrect whole-vector writes.

## Dependencies

The file depends on the amd64 `.def` parser, assembler support for SSE instructions, and the harness's ability to compare floating-point text results with the expected formatting. It also depends on flag masking semantics for `comiss`/`ucomiss` cases.

## Integration Points

It feeds Valgrind's `none/tests/amd64` instruction tests and validates SSE decoding and VEX/IR lowering. It integrates with expected stdout artifacts for the generated instruction test and overlaps with `insn_sse2.def` for conversion and packed integer behavior across ISA generations.

## Risks

Approximate operations (`rcpps`, `rsqrtps`, and scalar variants) can be sensitive to expected tolerance and formatting. Scalar lane preservation, memory versus register operand order, compare predicate encoding, and EFLAGS results are common regression areas. Non-temporal moves and `sfence` mainly validate decoding/execution without producing rich semantic output.

## Test/Build Signals

The strongest signal is a clean generated SSE instruction-test run with expected stdout. Localized failures by instruction family are meaningful: arithmetic failures suggest IR semantics, move/shuffle failures suggest lane placement, and `comiss`/`ucomiss` failures suggest flag handling.
