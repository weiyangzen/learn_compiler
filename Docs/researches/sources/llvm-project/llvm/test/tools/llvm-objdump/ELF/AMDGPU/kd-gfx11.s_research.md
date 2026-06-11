# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx11.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx11.s`
- Purpose: Same roundtrip pattern for gfx11, but with gfx11-specific fields such as `.amdhsa_inst_pref_size` and printed comment-only bits like `TRAP_ON_START`, `TRAP_ON_END`, and `IMAGE_OP`. It covers wave32/wave64 and explicit preference-size variations.
- Dependencies/integration/risk/study notes: Compared with gfx10, field set changes materially; `enable_private_segment` is also visible. Useful for studying architecture-specific descriptor schema drift across GPU generations.
