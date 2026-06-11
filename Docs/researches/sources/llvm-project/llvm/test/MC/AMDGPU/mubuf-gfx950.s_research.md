# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mubuf-gfx950.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mubuf-gfx950.s`
Purpose: checks gfx950-specific acceptance of `lds` forms on `buffer_load_dwordx3/x4` and documents poor unsupported-subtarget diagnostics. Important symbols/configuration: `GFX950` encodings are paired with generic `ERR` expectations for `gfx942`, `gfx803`, and `gfx1030`; the top `FIXME` notes current diagnostic quality is not ideal. Dependencies/integration: targets a narrow subtarget feature delta rather than general MUBUF behavior. Risks/study notes: the main value is feature gating, not parser breadth; the mismatched diagnostics are explicitly acknowledged, so this file is also a marker for future diagnostic cleanup.
