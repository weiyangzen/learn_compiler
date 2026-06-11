# Research: sources/llvm-project/llvm/test/MC/ELF/no-fixup.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/no-fixup.s`
Confirms no relocation/fixup is emitted for `b-a` when both labels reside in the same fragment. This is a minimal proof of constant folding within a fragment.
