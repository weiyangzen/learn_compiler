# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope_agpr.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope_agpr.s`
- Purpose: Extends kernel-scope symbol testing to `.kernel.agpr_count` on matrix/accumulator-capable GPUs.
- Important symbols/config: Runs on `gfx90a` and `gfx908`; uses `v_accvgpr_*` and `v_mfma_*` to grow AGPR/VGPR counts and show target-specific VGPR accounting.
- Dependencies: AGPR-aware register allocator/accounting in assembler; target features for matrix instructions.
- Integration role: Protects resource-count metadata for architectures where AGPRs interact with VGPR totals differently.
- Risks: AGPR/VGPR accounting differs between `gfx90a` and `gfx908`; mistakes here affect code object metadata and runtime launch configuration.
- Study notes: Compare identical AGPR use producing different VGPR totals on the two targets.
