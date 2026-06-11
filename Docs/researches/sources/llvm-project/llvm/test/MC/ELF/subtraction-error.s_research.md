# Research: sources/llvm-project/llvm/test/MC/ELF/subtraction-error.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/subtraction-error.s`
Purpose: ensures subtraction of symbols from different sections is diagnosed, not folded. This protects expression evaluation rules for relocatable differences and prevents incorrect absolute symbol creation.
