# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-64-intel.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-bf16-64-intel.s`
- Purpose: exhaustive positive MC encoding test for AVX10.2 BF16 instructions in 64-bit Intel syntax. Every case pairs an assembly spelling with a `FileCheck`ed byte sequence from `llvm-mc --show-encoding`.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1`. The file validates assembler parsing plus canonical Intel-syntax pretty-printing.
- Important symbols/instruction families: scalar/vector arithmetic (`vaddbf16`, `vsubbf16`, `vmulbf16`, `vdivbf16`, `vmaxbf16`, `vminbf16`), compare/classify (`vcmpbf16`, `vcomisbf16`, `vfpclassbf16`), FMA variants (`vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`), math helpers (`vgetexpbf16`, `vgetmantbf16`, `vreducebf16`, `vrndscalebf16`, `vrcpbf16`, `vrsqrtbf16`, `vsqrtbf16`, `vscalefbf16`).
- Coverage pattern: tests XMM/YMM/ZMM widths, `{k7}` masking, `{z}` zeroing, broadcast forms like `{1to8}/{1to16}/{1to32}`, immediates (mostly `123`), RIP-relative and indexed addressing, and boundary-ish displacements such as `2032/4064/8128` and negative offsets.
- Dependencies/integration role: this is coupled to LLVM X86 TableGen/MC encoding definitions for AVX10.2 BF16 EVEX forms. It is a regression net for parser, operand typing, mask/broadcast bits, and exact opcode bytes.
- Risks/study notes: it is broad but purely positive; it does not check illegal combinations or decoder round-trips. Because the file is large and repetitive, maintenance risk is silent copy/paste drift where one width/broadcast/displacement byte is wrong but looks plausible.
