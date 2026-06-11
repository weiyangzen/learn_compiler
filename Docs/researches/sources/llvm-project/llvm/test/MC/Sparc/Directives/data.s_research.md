# Research: sources/llvm-project/llvm/test/MC/Sparc/Directives/data.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Directives/data.s`
Purpose: directive parser/pretty-printer coverage for SPARC data directives. It shows `.proc` and `.register` are accepted but ignored, checks `.byte/.half/.uahalf/.word/.uaword`, and proves `.nword` maps to `.word` on SPARC32 and `.xword` on SPARC64; integration role is assembler directive compatibility, especially with GNU as behavior.
