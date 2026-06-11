# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx13-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx13-v4.s`
- Purpose: positive HSA v4 descriptor test for `gfx1310`.
- Important symbols/config: kernels `minimal`, `complete`, `special_sgpr`, `disabled_user_sgpr`; `complete` uses 32 user SGPRs and gfx13-legal directive set; `.foo` checks builtins report generation `13.1.0`.
- Dependencies: gfx13 descriptor emission, ELF/relocation machinery, metadata printer, and builtin `.amdgcn.*` symbols.
- Integration role: establishes baseline gfx13 encoding and verifies defaults/non-defaults analogous to gfx12 while omitting gfx125x-only fields like named barriers/preload settings.
- Risks/study notes: descriptor bytes differ subtly from gfx12; useful comparative file for what changed in gfx13 vs gfx12/gfx9.
