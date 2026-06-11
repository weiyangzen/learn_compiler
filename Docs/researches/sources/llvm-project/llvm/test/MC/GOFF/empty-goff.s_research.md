# Research: sources/llvm-project/llvm/test/MC/GOFF/empty-goff.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/GOFF/empty-goff.s`
Purpose: binary-format sanity test for emitting an otherwise empty GOFF object on z/OS. It checks raw header/end record bytes with `od`, so it guards low-level object writer record structure and version/arch fields.
