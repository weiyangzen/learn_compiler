# Research: sources/valgrind/none/tests/x86/insn_sse.def

## Purpose

`insn_sse.def` defines SSE1 and related MMX-extension instruction cases for Valgrind's x86 instruction tests. It emphasizes packed and scalar single-precision floating operations, XMM moves, comparisons, conversions, reciprocal/square-root approximations, shuffles, and memory/register operand variants.

## Important APIs/Data Structures

The fixture uses typed operands such as `xmm.ps`, `xmm.uq`, `m128.ps`, `m64.ps`, `m32.ps`, `mm.sd`, `r32.sd`, `eflags[mask,value]`, and `imm8`. It covers `addps/addss`, logical `andps/andnps/orps/xorps`, `cmp*ps/cmp*ss`, `comiss/ucomiss`, `cvt*`, `div*`, `max*`, `min*`, `mov*`, `mul*`, `rcp*`, `rsqrt*`, `sqrt*`, `shufps`, `unpck*`, plus selected MMX extension instructions.

## Control Flow

There is no direct code execution in the file. External generation should parse each record, set XMM/MMX/register/memory inputs, run the instruction, and compare the specified destination lanes or flag mask.

## Dependencies

The file depends on the Valgrind instruction-test generator's SSE operand grammar, host assembler support for SSE mnemonics, and stable floating formatting for approximate operations. It also depends on correct handling of aligned versus unaligned XMM memory forms by the generated harness.

## Integration Points

It integrates with VEX's SSE decoder and IR helpers for scalar-lane preservation, comparison masks, conversion rounding/truncation, and flag-producing scalar compares. It complements `insn_sse2.def`, which extends coverage to double precision and 128-bit packed integer operations.

## Risks

Risks include approximate instruction tolerances for `rcpps`, `rcpss`, `rsqrtps`, and `rsqrtss`, scalar instruction upper-lane preservation mistakes, and host-specific floating text differences. Memory alignment expectations must be kept clear for `movaps` and unaligned move forms.

## Test/Build Signals

Strong signals are generated tests that assemble with SSE enabled, match vector outputs for packed/scalar arithmetic and comparisons, preserve upper lanes for scalar forms, and report expected `eflags` masks for `comiss`/`ucomiss`.
