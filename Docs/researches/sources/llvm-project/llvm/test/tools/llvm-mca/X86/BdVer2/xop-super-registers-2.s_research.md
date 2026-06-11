# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/xop-super-registers-2.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/xop-super-registers-2.s`
- Purpose: similar super-register test, but with `vpermil2pd` writing `%xmm2` instead of `vfrczpd`, creating a shorter-latency partial-register update in the same YMM dependency chain.
- Important configuration: same timeline setup as the previous file.
- Important symbols/data: `vpermil2pd $15, %xmm3, %xmm5, %xmm1, %xmm2` is modeled as 1 uop, latency 3, throughput 1.0; total cycles drop versus the `vfrczpd` variant while the rest of the YMM arithmetic chain stays structurally identical.
- Dependencies/integration: isolates whether the super-register hazard remains correct even when the middle XMM instruction is cheaper and differently resourced (`PdFPU1` + `PdFPXBR`).
- Risks/study notes: best read side-by-side with `xop-super-registers-1.s`; the differential behavior documents how much of the stall comes from XMM/YMM overlap versus the specific XOP opcode cost.
