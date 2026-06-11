# Research: sources/llvm-project/llvm/test/MC/AMDGPU/smrd.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/smrd.s`
Purpose: broad SMRD/SMEM baseline coverage for SI/CI/VI generations, especially older scalar load encodings and offset handling. Important symbols/configuration: `GCN`, `CI`, `VI`, `NOSI`, and `NOVI` checks show the transition from compact SI-style encodings to expanded VI encodings, plus immediate-offset size rules. Dependencies/integration: covers `s_load_*`, `s_buffer_load_*`, cache invalidation, and `s_memtime`, including special registers like `tba`, `tma`, and `ttmp`. Risks/study notes: strong reference for legacy-vs-modern scalar load encoding differences and for CI’s widened immediate-offset support beyond SI.
