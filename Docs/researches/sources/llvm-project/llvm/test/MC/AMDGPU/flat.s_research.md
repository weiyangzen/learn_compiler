# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat.s`
- Purpose: broad MC test for classic FLAT memory instructions and atomics on CI/VI, with negative coverage on earlier GPUs and VI-specific rejections for some opcodes.
- Important symbols/config: `RUN` lines split encoding checks (`CI`, `VI`, `CIVI`) from diagnostics (`NOSI`, `NOVI`); tested features include `glc/slc`, flat load/store widths, atomic return vs no-return forms, integer and floating atomic families, and x2 variants.
- Integration/risk/study notes: this is a canonical opcode mapping file for FLAT space, especially the opcode-number swaps between CI and VI for several load/store widths and atomic ranges. Risks are mostly maintenance-related because the file is long and repetitive; it is best studied as grouped opcode families rather than line-by-line.
