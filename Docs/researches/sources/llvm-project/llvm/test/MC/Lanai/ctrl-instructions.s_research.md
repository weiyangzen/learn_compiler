# Research: sources/llvm-project/llvm/test/MC/Lanai/ctrl-instructions.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Lanai/ctrl-instructions.s`
Focused Lanai control-flow fixup test for `bt` to local and external labels. It depends on textual encoding plus `FIXUP_LANAI_25`, integrating as a relocation/fixup sanity check. Risk is minimal; this is a compact branch-fixup regression.
