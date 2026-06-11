# Research: sources/llvm-project/llvm/test/MC/AMDGPU/add-sub-no-carry.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/add-sub-no-carry.s`
Purpose: verifies GFX9-only no-carry integer vector add/sub/subrev instructions and expected failures on older GPUs.
Important symbols/configuration: `gfx900` positive path; `fiji`/`bonaire` negative paths; covers e32/e64 forms and literal/SGPR/VGPR operand combinations.
Dependencies/integration: instruction availability by subtarget plus operand-form legality.
Risks/study notes: comments note pre-gfx9 diagnostics are still imperfect; the test locks current behavior rather than ideal behavior.
