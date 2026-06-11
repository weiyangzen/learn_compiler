# Research: sources/llvm-project/llvm/test/MC/ELF/section-unique-err2.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err2.s`
Purpose: rejects negative unique section IDs. It specifically constrains parser/semantic validation for `unique, -1`, guarding ELF emitter assumptions about positive identifiers.
