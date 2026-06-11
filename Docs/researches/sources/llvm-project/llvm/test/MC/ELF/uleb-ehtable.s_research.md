# Research: sources/llvm-project/llvm/test/MC/ELF/uleb-ehtable.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/uleb-ehtable.s`
Purpose: regression for `.uleb128` size/padding in exception-table-like layouts when large gaps and alignment interact. It depends on exact section bytes and protects assembler fragment sizing around `.balign` plus relocatable ULEB expressions.
