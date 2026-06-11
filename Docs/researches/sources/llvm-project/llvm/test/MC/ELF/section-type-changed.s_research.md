# Research: sources/llvm-project/llvm/test/MC/ELF/section-type-changed.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-type-changed.s`
Purpose: rejects incompatible later section type changes while allowing the GNU `.eh_frame` unwind/progbits compatibility case. It exercises `.section` and `.pushsection` type reconciliation logic; main risk is either over-accepting illegal type changes or regressing the special `.eh_frame` exception.
