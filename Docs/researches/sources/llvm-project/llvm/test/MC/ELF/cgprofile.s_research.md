# Research: sources/llvm-project/llvm/test/MC/ELF/cgprofile.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cgprofile.s`
Exercises `.cg_profile` section generation, relocation section shape, symbol handling for quoted/global/local names, and readback via `--cg-profile`. Integration role: validates LLVM’s custom `SHT_LLVM_CALL_GRAPH_PROFILE` metadata pipeline end to end.
