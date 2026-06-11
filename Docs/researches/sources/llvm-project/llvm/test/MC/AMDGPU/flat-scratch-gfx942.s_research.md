# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch-gfx942.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch-gfx942.s`
- Purpose: exhaustive positive MC encoding test for `scratch_load_*` and `scratch_store_*` on `gfx942`, also accepted on `gfx950`; it validates assembler output bytes rather than diagnostics.
- Important symbols/config: `RUN` uses `llvm-mc -triple=amdgcn -mcpu=gfx942/gfx950 -show-encoding` with `FileCheck -check-prefix=GFX942`; the matrix spans address forms (`off`, `v4`, `s6`), scalar/vector/accumulator destinations and sources (`v*`, `a*`), width variants (`dwordx2/x3/x4`), sign/zero-extending loads, `_d16` / `_d16_hi` forms, and small immediates via `offset:16`.
- Integration/risk/study notes: this file is ABI/tooling-relevant because it locks exact opcode field layouts for scratch instructions on late GFX9.4x hardware; risks are mainly matrix drift and blind spots outside the enumerated combinations, but it is a strong reference for opcode-family byte patterns such as load/store opcode nibble changes and the destination class encoding differences between `a` and `v`.
