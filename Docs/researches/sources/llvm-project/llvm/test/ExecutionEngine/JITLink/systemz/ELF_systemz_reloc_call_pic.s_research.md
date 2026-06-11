# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_call_pic.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_call_pic.s`
Purpose: PIC call-relocation test suite for local calls, external PLT calls that must keep stubs, PLT stub contents, and external calls relaxed from PLT to direct branch when in range. Important symbols are `test_call_local`, `test_call_extern_plt`, `test_call_extern_plt_stub`, and `test_call_extern`; checks inspect both call displacements and GOT/stub contents under fixed slab placement. Dependencies are absolute externals with chosen addresses to force in-range vs out-of-range cases. Integration role: exercises SystemZ `R_390_PC32DBL` / `R_390_PLT32DBL` lowering and post-allocation relaxation; risk is address-layout sensitivity.
