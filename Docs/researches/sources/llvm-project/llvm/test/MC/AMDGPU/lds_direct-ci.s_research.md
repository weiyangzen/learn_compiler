# Research: sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-ci.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-ci.s`
- Purpose: positive printer/encoding test for `lds_direct` operand spelling on CI (`bonaire`).
- Important symbols/config: `v_readfirstlane_b32`, `v_readlane_b32`, `v_writelane_b32` accept `lds_direct` and print normalized `src_lds_direct`.
- Dependencies: operand parser aliases and encoder for LDS-direct source selection.
- Integration role: verifies aliasing between user syntax and canonical internal operand spelling.
- Risks/study notes: narrow but useful for operand-name normalization; if parser aliases change, this file will catch it.
