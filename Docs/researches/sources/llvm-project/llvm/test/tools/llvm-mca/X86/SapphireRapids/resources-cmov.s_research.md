# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-cmov.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-cmov.s`
Large matrix test covering every condition-code variant of `cmov` in 16/32/64-bit register and memory-source forms. Purpose is broad consistency: all register forms are 1 uOp, 1-cycle, `0.50` throughput; memory forms add one load uOp and port pressure on `SPRPort02/03/10` while execution stays split across `SPRPort00/06`. Risk/study note: this file is intentionally repetitive because condition aliases should not diverge in scheduling.
