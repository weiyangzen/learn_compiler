# Research: sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-packed.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-packed.s`
Purpose: verifies packed-D16 buffer/tbuffer format operand expectations on gfx810/gfx900 and rejection on fiji.
Important symbols/configuration: packed forms use shorter VGPR destination/source groups for `xy/xyz/xyzw`.
Dependencies/integration: subtarget-dependent operand-width interpretation for D16 packed data formats.
Risks/study notes: paired with the unpacked file; together they define the architecture split in register-count expectations.
