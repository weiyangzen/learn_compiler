# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-att.s`
Purpose: encode-regression test for 32-bit AT&T AVX-VNNI-INT8 forms under `llvm-mc -triple i686 ... -mattr=+avxvnniint8 --show-encoding`. Important symbols/config: six mnemonics (`vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`), XMM/YMM register forms, and varied SIB/displacement memory operands. Integration role: checks X86 MC parser/encoder and printed asm agree with `FileCheck`; risk/study note: encode-only coverage, no semantic execution, decode, or EVEX/ZMM cases.
