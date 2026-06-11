# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_large_static_personality_encodings.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_large_static_personality_encodings.s`
Purpose: tests large-code-model `.eh_frame` personality pointer encodings: direct `absptr` and indirect PC-relative sdata8 through `DW.ref.__gxx_personality_v0`. Functions `pe_absptr` and `pe_indir_pcrel_sdata8` each emit distinct exception metadata, and checks look for CIE personality edges to both `__gxx_personality_v0` and the indirection cell. Integration role: ensures JITLink decodes non-default DWARF personality encodings. Risk: subtle encoding-specific coverage only.
