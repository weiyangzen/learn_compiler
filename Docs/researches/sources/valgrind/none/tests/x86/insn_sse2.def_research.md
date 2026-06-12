# Research: sources/valgrind/none/tests/x86/insn_sse2.def

## Purpose

`insn_sse2.def` extends x86 instruction fixture coverage to SSE2. It tests packed and scalar double-precision floating point, 128-bit packed integer operations, XMM/MMX transfers, fences, non-temporal moves, byte-shift instructions, and double/float/integer conversions.

## Important APIs/Data Structures

Records use typed operands such as `xmm.pd`, `xmm.sd`, `xmm.uq`, `xmm.sw`, `m128`, `m64`, `mm`, `r32`, `imm8`, and `eflags`. Covered mnemonics include `addpd/addsd`, `andpd/andnpd`, `cmp*pd/cmp*sd`, `comisd/ucomisd`, `cvt*`, `div*`, `lfence`, `mfence`, `movapd/movdqa/movdqu/movdq2q/movq2dq`, `movnt*`, packed integer `p*` operations, `pslldq/psrldq`, `shufpd`, `sqrtpd/sqrtsd`, and unpack forms.

## Control Flow

The file contains no runtime control flow. A generator should iterate through records, initialize the typed operands, execute a single instruction, and compare the chosen destination or flag mask against the expected result.

## Dependencies

It depends on the generator's SSE2 grammar, IA-32 assembler support for SSE2, and a Valgrind test configuration that can run or translate SSE2 instructions. It also relies on deterministic formatting for floating results and exact bit-level vector comparison for integer cases.

## Integration Points

This fixture integrates with Valgrind/VEX SSE2 decoding, vector lane operations, scalar double upper-lane preservation, 128-bit load/store translation, and memory-fence instruction handling. It is a central regression surface for x86 programs compiled for Pentium 4-era and later CPUs.

## Risks

High-risk cases include byte shift counts for `pslldq`/`psrldq`, signed and unsigned saturation, lane ordering in unpack/shuffle records, scalar double lane preservation, and feature-gated instructions on older hosts. Fence tests only prove decode/translation survival, not deep memory ordering.

## Test/Build Signals

Good signals are generated tests that assemble with SSE2 enabled, match packed integer and floating outputs, correctly report `comisd`/`ucomisd` flags, and successfully execute fence and non-temporal move records under Valgrind.
