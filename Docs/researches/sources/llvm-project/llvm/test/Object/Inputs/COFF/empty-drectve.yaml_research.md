# Research: sources/llvm-project/llvm/test/Object/Inputs/COFF/empty-drectve.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/empty-drectve.yaml`
Purpose: minimal COFF object containing an empty `.drectve` linker-directive section. Important symbols are the `.drectve` section itself with `IMAGE_SCN_LNK_INFO|IMAGE_SCN_LNK_REMOVE` and a matching static section symbol. Study note: useful for testing that an empty directive section is preserved/parsed without requiring any directive payload.
