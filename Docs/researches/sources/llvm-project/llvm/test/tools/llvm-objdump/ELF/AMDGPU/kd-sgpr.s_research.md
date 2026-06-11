# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-sgpr.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-sgpr.s`
- Purpose: Tests how disassembly computes normalized `.amdhsa_next_free_sgpr` from raw SGPR-count-affecting directives and reserve bits. Three variants isolate only `next_free_sgpr`, only reserve directives, and both combined.
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_reserve_flat_scratch`, `.amdhsa_reserve_xnack_mask`, `.amdhsa_reserve_vcc`, and `.amdhsa_next_free_sgpr`. This is a precise study file for granulation/rounding semantics rather than raw encoding.
