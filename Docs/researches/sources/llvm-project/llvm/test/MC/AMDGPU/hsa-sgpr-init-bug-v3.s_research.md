# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sgpr-init-bug-v3.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sgpr-init-bug-v3.s`
- Purpose: object-level regression test for the SGPR-init/granulation quirk on gfx8-class HSA descriptors.
- Important symbols/config: target `gfx802`; comment says assembler corrects bug by setting `GRANULATED_WAVEFRONT_SGPR_COUNT` to `11`; verified via `.rodata` bytes.
- Dependencies: descriptor encoder’s architecture-specific SGPR workaround logic.
- Integration role: protects a hardware/ABI compatibility fix from silent regression.
- Risks/study notes: byte-level only, so intent lives mostly in comments; useful when touching SGPR granulation formulas.
