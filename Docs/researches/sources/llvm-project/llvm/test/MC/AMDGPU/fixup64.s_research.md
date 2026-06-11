# Research: sources/llvm-project/llvm/test/MC/AMDGPU/fixup64.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/fixup64.s`
Purpose: tests 64-bit fixup support on newer GPUs and rejects the same operands on older SI. Important cases are `s_mov_b64` with section-difference expressions, `sym@abs64`, and `callee@rel64`, plus a 32-bit control case that remains legal everywhere. Dependencies are 64-bit immediate/fixup plumbing, target support checks, and fixup kinds `FK_Data_8`/`FK_PCRel_8`. Integration role: locks down when 64-bit symbolic immediates became legal in AMDGPU MC. Risks/study notes: this is an ABI/tooling-relevant change because it impacts relocation width and emitted object semantics, not just parsing.
