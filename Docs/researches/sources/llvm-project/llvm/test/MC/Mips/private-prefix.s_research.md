# Research: sources/llvm-project/llvm/test/MC/Mips/private-prefix.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/private-prefix.s`
- Purpose/coverage: checks private temporary label prefix differences by ABI, expecting `$tmp0` for O32 and `.Ltmp0` for N32/N64 during `li.d` expansion.
- Notes: This is printer/macro-expansion coverage with ABI-sensitive symbol naming. It matters for compatibility with downstream tools that may inspect temp labels in assembly output.
