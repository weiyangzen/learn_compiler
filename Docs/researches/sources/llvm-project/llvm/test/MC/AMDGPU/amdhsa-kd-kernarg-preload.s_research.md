# Research: sources/llvm-project/llvm/test/MC/AMDGPU/amdhsa-kd-kernarg-preload.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdhsa-kd-kernarg-preload.s`
Purpose: verifies kernarg preload SGPRs affect the emitted HSA kernel descriptor’s granulated SGPR count.
Important symbols/configuration: target `gfx942`; `.amdhsa_user_sgpr_kernarg_preload_length 9`, `next_free_sgpr 0`, `accum_offset 4`.
Dependencies/integration: tests kernel-descriptor field derivation in `.rodata`, not instruction encoding.
Risks/study notes: the byte check is comparing against a previous incorrect encoding pattern; good regression for descriptor accounting logic.
