# Research: sources/valgrind/none/tests/amd64/insn_sse2.def

## Purpose

This definition file is the amd64 SSE2 instruction regression table. It extends the SSE coverage to packed/scalar double-precision floating point, 128-bit integer SIMD operations, SSE2 conversion paths, quadword arithmetic, doubleword/quadword shifts, memory fences, and non-temporal stores.

## Important APIs/Data Structures

The file uses the same `.def` testcase grammar: mnemonics plus typed operands and expected result slots. It uses packed double operands (`.pd`), single and double precision conversion operands, signed and unsigned integer lanes across bytes/words/dwords/qwords, XMM/MMX transfer forms, memory operands, immediates, and `rflags` expectations.

Instruction groups include floating-point arithmetic and comparisons (`addpd`, `addsd`, `cmp*pd`, `cmp*sd`, `comisd`, `ucomisd`), conversions (`cvtdq2pd`, `cvtpd2dq`, `cvtsd2si`, truncating variants), moves (`movapd`, `movdqa`, `movdqu`, `movq2dq`, `movdq2q`, `movsd`), packed integer arithmetic/comparison/logical operations, `pslldq`/`psrldq` byte shifts, `paddq`/`psubq`, `pmuludq`, and `lfence`/`mfence`.

## Control Flow

There is no procedural control flow. The harness executes each line independently. The table is organized so register and memory variants sit near each other, with immediate sweep cases for byte shifts and multiple operand widths for move/extract/insert instructions.

## Dependencies

The test depends on SSE2-capable amd64 assembly and execution/emulation, plus the Valgrind instruction-test generator's support for XMM, MMX, memory, integer register, immediate, floating-point, and flag result types. It also depends on deterministic rounding behavior for conversion cases.

## Integration Points

This file is a central input to Valgrind's amd64 instruction regression suite. It exercises decoder and IR paths that are shared by higher SIMD extensions, especially XMM integer operations, floating-point compare flag handling, and memory/register move forms.

## Risks

High-risk areas include scalar double upper-lane preservation, signed versus unsigned integer lanes, byte-shift edge counts in `pslldq`/`psrldq`, MMX/XMM transfer semantics, and conversion rounding/truncation. Fence and non-temporal instructions may pass syntactically while still leaving weak semantic coverage.

## Test/Build Signals

Passing the generated SSE2 instruction test and matching stdout are the key signals. Failures clustered around conversion mnemonics point to rounding or width bugs; failures around `movdqa`/`movdqu` and non-temporal stores point to memory alignment or store handling; failures around packed integer operations usually identify lane typing mistakes.
