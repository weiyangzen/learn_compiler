# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_kernel_scope.s`
- Purpose: Tests special assembler symbols `.kernel.sgpr_count` and `.kernel.vgpr_count` and their scope/reset behavior across kernels.
- Important symbols/config: `.amdgpu_hsa_kernel` starts fresh counters; expressions can use these symbols to allocate later registers (`A`, `B`, `C`, `D`, `E`).
- Dependencies: `llvm-mc` symbol/evaluation machinery and register usage tracking.
- Integration role: Validates that kernel-local resource accounting is exposed as assembly expressions and resets correctly between kernels/text sections.
- Risks: Off-by-one counting or failing to reset counts can corrupt emitted metadata and downstream occupancy/resource calculations.
- Study notes: The later `K3` block is the key semantic test: counts are observable mid-assembly and feed back into operand selection.
