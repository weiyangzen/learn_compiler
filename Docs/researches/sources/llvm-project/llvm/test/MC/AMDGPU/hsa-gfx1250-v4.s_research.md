# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx1250-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx1250-v4.s`
- Purpose: positive HSA v4 descriptor test for `gfx1250`, extending gfx12 coverage with wave32-only limits, named barriers, kernarg preload fields, max LDS, and 1024 VGPR support.
- Important symbols/config: kernels add `max_lds_size` and `max_vgprs`; `W64-ERR` run ensures `1024` VGPRs are invalid when forcing wave64; `complete` uses `.amdhsa_user_sgpr_kernarg_preload_*` and `.amdhsa_named_barrier_count`.
- Dependencies: gfx1250-specific resource accounting and descriptor encoder; ELF/objdump/readelf checks.
- Integration role: validates newer descriptor fields and generation-specific defaults like emitted `.amdhsa_reserve_xnack_mask 1`.
- Risks/study notes: strongest ABI regression file in this subset for late gfx12.x; byte checks prove exact encoding, not just parsing.
