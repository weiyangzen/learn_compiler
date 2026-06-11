# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch-instructions.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch-instructions.s`
- Purpose: cross-generation behavior test for flat-scratch instructions, mixing accepted encodings on `gfx900`/`gfx1010` with expected rejections on `tonga`.
- Important symbols/config: separate `RUN` lines check encoding (`GFX9`, `GFX10`) and diagnostics (`GFX9-ERR`, `GFX10-ERR`, `VI-ERR`); covered features include `dlc`, signed offset ranges, `glc/slc`, SGPR base forms (`s1`, `m0`, `exec_lo`), invalid SGPRs (`exec_hi`), and illegal dual-offset operand shapes (`v2, s1`).
- Integration/risk/study notes: this file documents semantic differences, not just opcode bytes: GFX10 uses a 12-bit signed offset while GFX9 allows 13-bit signed ranges, and `dlc` is only legal on newer parts. The `FIXME` comments show known parser/diagnostic gaps, so it is useful both as a regression harness and as a map of unfinished validation logic.
