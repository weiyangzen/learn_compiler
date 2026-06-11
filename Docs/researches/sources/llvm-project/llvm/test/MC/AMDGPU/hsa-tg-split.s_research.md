# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-tg-split.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-tg-split.s`
- Purpose: positive targeted test for default `tg_split` behavior on `gfx90a` with `+tgsplit`.
- Important symbols/config: target string includes `:xnack+`; kernel only sets required fields plus `.amdhsa_accum_offset 4`, while expected printed defaults include `.amdhsa_tg_split 1`.
- Dependencies: target-feature propagation from `-mattr=+tgsplit` into descriptor defaults.
- Integration role: ensures feature flags influence emitted HSA kernel descriptors even without explicit `.amdhsa_tg_split`.
- Risks/study notes: this is a defaulting test, so changing feature-default policy will break both text and bytes.
