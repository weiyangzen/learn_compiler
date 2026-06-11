# Research: sources/llvm-project/llvm/test/MC/MachO/bad-indirect-symbols.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-indirect-symbols.s`
Purpose: negative test ensuring `.indirect_symbol` is only allowed in symbol pointer or stub sections. The invalid placement at label `x` must diagnose precisely. Study note: section-type context is part of the directive contract.
