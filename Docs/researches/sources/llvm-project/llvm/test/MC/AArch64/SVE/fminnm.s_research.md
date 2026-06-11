# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm.s`
- Positive encoding/disassembly coverage for `fminnm` immediate and register forms.
- Uses the usual LLVM MC matrix and includes `movprfx` compatibility checks for immediate and vector cases.
- Study note: compare against `fmin.s` for opcode-table differences only; semantics and parser shape are intentionally parallel.
