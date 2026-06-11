# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-att.s

Source group: `group-006970-7de8ac5405e5`
Grouped report: `Docs/researches/groups/group-006970-7de8ac5405e5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-att.s`
- Purpose: 32-bit AT&T-syntax MC test for AVX10.2 `vminmax*` instructions, including packed and scalar forms.
- Configuration: `llvm-mc -triple i386 --show-encoding`. Every case ends with immediate `123` (`0x7b`), making the file a direct check of opcode + EVEX prefix + immediate placement.
- Important instruction families: packed `vminmaxbf16`, `vminmaxpd`, `vminmaxph`, `vminmaxps`; scalar `vminmaxsd`, `vminmaxsh`, `vminmaxss`.
- Coverage focus: vector widths `xmm`/`ymm`/`zmm`, `{k7}` and `{z}`, `{sae}` on forms that support it, memory broadcasts, scalar memory operands, and displacement edge cases. Packed forms use opcode byte `0x52`; scalar forms use `0x53`.
- Dependencies and integration role: depends on X86 MC support for EVEX immediate-operand instructions and AT&T pretty-printing. It guards the new min/max instruction encodings and operand rules in 32-bit mode.
- Risks: immediate coverage is narrow, so only one legal immediate encoding pattern is exercised. The tests verify encoding shape, not the meaning of the immediate control bits or runtime min/max semantics.
- Study notes: this file is useful for spotting tuple-scaling and scalar-memory size effects; the smaller displacement limits on `sd`/`sh`/`ss` forms reflect narrower tuple types than the packed vector cases.
