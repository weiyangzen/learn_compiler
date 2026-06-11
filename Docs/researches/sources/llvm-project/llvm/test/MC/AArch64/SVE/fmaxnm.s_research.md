# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxnm.s`
- Positive encoding/disassembly test for `fmaxnm` immediate and register forms.
- Like `fmax.s`, it checks literal canonicalization, SVE/SME gating, unknown decode fallback, and `movprfx` compatibility.
- Study note: compare opcode bytes here against `fmax.s` to understand how LLVM separates NaN-handling variants in the instruction tables.
