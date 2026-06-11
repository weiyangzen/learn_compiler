# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-hex.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-hex.s`
Purpose: verify Intel MASM-style hexadecimal literals with `h/H` suffix parse correctly under `-masm-integers`. Important symbols/config: cases like `10h`, `0fh`, `0a2h`, `2a2h`, and equivalent C-style hex literals. Integration role: parser/constant-folding test; risk/study note: good study file for accepted Intel numeric spellings.
