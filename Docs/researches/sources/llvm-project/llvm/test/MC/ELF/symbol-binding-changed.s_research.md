# Research: sources/llvm-project/llvm/test/MC/ELF/symbol-binding-changed.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/symbol-binding-changed.s`
Purpose: checks legal and illegal symbol binding transitions among local/global/weak. Important cases are local→global error, global→weak warning, weak→local error, and idempotent repeated directives; risk is binding mutation rules diverging from GNU as.
