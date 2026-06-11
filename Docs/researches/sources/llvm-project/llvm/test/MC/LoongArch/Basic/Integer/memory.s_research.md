# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/memory.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/memory.s`
Main integer memory-access encoding suite for LoongArch. Shared coverage spans `ld/st` byte/half/word, unsigned loads, and `preld`; LA64 adds `ld.wu`, `ld.d/st.d`, indexed `ldx/stx`, and pointer forms `ldptr/stptr`; it integrates as central addressing-mode coverage. Risk is target-conditional surface area; study shared base-offset ops before LA64 indexed/pointer extensions.
