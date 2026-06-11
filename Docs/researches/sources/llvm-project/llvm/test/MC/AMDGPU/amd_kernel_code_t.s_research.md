# Research: sources/llvm-project/llvm/test/MC/AMDGPU/amd_kernel_code_t.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/amd_kernel_code_t.s`
Purpose: tests `.amd_kernel_code_t` field evaluation with symbols defined before vs after use.
Important symbols/configuration: `known` and `unknown` symbols; fields like `is_dynamic_callstack`, `wavefront_sgpr_count`, `granulated_workitem_vgpr_count`, `enable_sgpr_workgroup_id_x`.
Dependencies/integration: parser/evaluator for AMD kernel descriptor pseudo-structure in both asm printing and object bytes.
Risks/study notes: demonstrates that unresolved-at-parse-time expressions are preserved symbolically in asm output and later resolve in object emission.
