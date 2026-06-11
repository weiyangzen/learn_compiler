# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_plt.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_plt.s`
Purpose: PLT relocation checks for `R_390_PLT32`, `R_390_PLT64`, and `R_390_PLT32DBL`. Data slots `test_plt*_{foo,bar}` must resolve to stub deltas, not raw target deltas. Dependencies are slab layout and distant externals to force stubs. Integration role: validates JITLink’s stub-address use for PLT relocations across widths.
