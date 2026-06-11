# Research: sources/llvm-project/llvm/test/MC/ELF/symver-pr23914.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/symver-pr23914.s`
Purpose: regression for versioned symbol spelling with `@@@` in a long name. It checks exact emitted symbol-name normalization and guards a previously broken corner case in `.symver` parsing.
