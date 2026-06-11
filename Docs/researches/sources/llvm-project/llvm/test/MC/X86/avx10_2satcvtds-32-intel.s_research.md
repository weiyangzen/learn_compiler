# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-32-intel.s

Source group: `group-006973-211f99829ee4`
Grouped report: `Docs/researches/groups/group-006973-211f99829ee4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-32-intel.s`
Purpose: positive MC regression test for AVX10.2 truncate-convert instructions in 32-bit Intel syntax. The `RUN` line drives `llvm-mc` with `-triple i386`, Intel parsing, Intel output variant, and `FileCheck` against exact printed mnemonics plus emitted bytes.

Important symbols/configuration: coverage is broad across scalar `vcvttsd2sis`/`vcvttsd2usis`/`vcvttss2sis`/`vcvttss2usis` and vector `vcvttpd2dqs|qqs|udqs|uqqs`, `vcvttps2dqs|qqs|udqs|uqqs`. The checks exercise EVEX features visible in syntax: `{sae}`, opmask `{k7}`, zeroing `{z}`, and memory broadcast forms like `{1to2}`, `{1to4}`, `{1to8}`, `{1to16}`. Signed vs unsigned families consistently differ by opcode byte `0x6d` vs `0x6c`.

Dependencies/integration role: depends on LLVM’s X86 MC assembler, EVEX encoder, Intel syntax parser/printer, and `FileCheck`. It is a leaf regression test for the assembler/disassembler contract: if instruction definitions or EVEX operand handling change, this file should catch byte-level regressions.

Risks: the file is very repetitive, so omissions are easy to miss even with large coverage. It validates only successful encodings, not diagnostics. The displacement choices (`1016`, `-1024`, `508`, `-512`, large absolute offsets) suggest compressed-disp and boundary coverage, but the intent is implicit rather than documented.

Study notes: track patterns instead of individual lines. Scalar forms test GPR destination width and memory element width; vector forms test lane-size scaling plus mask/SAE/broadcast interactions. The EVEX prefix fourth byte changes systematically with masking/zeroing/broadcast/SAE, making this a good reference for encoding deltas.
