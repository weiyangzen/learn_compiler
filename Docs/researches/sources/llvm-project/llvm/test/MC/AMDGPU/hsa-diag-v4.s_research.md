# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-diag-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-diag-v4.s`
- Purpose: large negative coverage for HSA code object v4 directive validation across multiple GPU generations and non-HSA triples.
- Important symbols/config: many `RUN` lines vary `-mcpu`, triple, and features; `CHECK` prefixes encode expected behavior per generation (`GFX8`, `GFX10PLUS`, `GFX90A`, `NOWGP`, `NONAMDHSA`).
- Dependencies: `.amdgcn_target` matcher, `.amdhsa_kernel` parser, generation-specific directive availability, required-field validation, and range checking.
- Integration role: validates semantic rules for directives like `.amdhsa_accum_offset`, `.amdhsa_tg_split`, `.amdhsa_wavefront_size32`, `.amdhsa_shared_vgpr_count`, `inst_pref_size`, and legacy bits rejected on newer GPUs.
- Risks/study notes: this is a policy matrix more than a format test; failures can come from changing defaults, required directives, or target support tables. Good reference for which directives are gated by gfx generation.
