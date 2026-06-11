# Research: sources/llvm-project/llvm/test/MC/ELF/relax-all-flag.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relax-all-flag.s`
Shows `-mc-relax-all` forces a short self-jump to relax to near form (`e9`) even when short form (`eb`) would suffice. It isolates the command-line relaxation policy from normal branch-distance logic.
