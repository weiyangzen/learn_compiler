# Research: sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-gfx10.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-gfx10.s`
Mixed positive/negative test for `lds_direct` on `gfx1010`. It proves GFX10 accepts lane-transfer instructions (`v_readfirstlane_b32`, `v_readlane_b32`, `v_writelane_b32`) with concrete encodings, while still rejecting other uses such as `v_permlane*`, `REV` forms, and several `subrev`/packed shift families. Dependencies are `llvm-mc`, `FileCheck`, and dual prefixes `GFX10` for encodings plus `NOGFX10` for diagnostics. Risk: the file is architecture-specific and easy to desynchronize if operand legality changes between lane ops and general VOP validation.
