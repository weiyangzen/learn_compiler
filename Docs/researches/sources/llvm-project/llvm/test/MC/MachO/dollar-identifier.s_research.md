# Research: sources/llvm-project/llvm/test/MC/MachO/dollar-identifier.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/dollar-identifier.s`
Purpose: ensures `$` can appear in an identifier/expression context on Darwin x86_64, here via `.long $1`. The check is only for assembler round-trip text. Study note: this is a lexer/parser corner case.
