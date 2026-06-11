# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc.s`
Purpose: Positive encoding/disassembly/feature-gating for SiFive 4x4 FP widening matrix MAC.
Important symbols/configuration: Requires `+v,+xsfvfwmaccqqq`; tests `sf.vfwmacc.4x4x4` with `vd=v8` and `vd=v0` to confirm legal destinations and distinct encodings.
Dependencies/integration: Covers custom opcode lowering plus disassembler round-trip for `XSfvfwmaccqqq`.
Risks/study notes: Pair with the invalid file to see the exact legal/illegal overlap boundary. The test shows `v0` is legal as destination here when not used as mask.
