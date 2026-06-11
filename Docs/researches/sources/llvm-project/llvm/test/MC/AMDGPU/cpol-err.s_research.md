# Research: sources/llvm-project/llvm/test/MC/AMDGPU/cpol-err.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/cpol-err.s`
Purpose: negative coverage for cache policy (`cpol`) and related modifier validation on gfx900.
Important symbols/configuration: invalid `cpol:2`, unsupported `dlc`, forbidden `glc` on some atomics, duplicate `glc/noglc`, and invalid SMEM cache-policy combos.
Dependencies/integration: parser and semantic validation of cache modifiers across scratch/global/SMEM instruction classes.
Risks/study notes: this is policy-heavy; modifier legality varies by instruction family and GPU.
