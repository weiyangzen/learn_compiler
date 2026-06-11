# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-multi-find.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-multi-find.s`
- Purpose/role: checks that one indexed name can map to multiple DIE entries and `-find` prints both.
- Key points: the single `foo` name entry list contains two `DW_TAG_subprogram` references into the same CU. Study this for list-termination and multi-hit behavior in `.debug_names`.
