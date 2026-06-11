# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-store.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-store.s`
- Purpose: large matrix test for X280 strided vector load cost modeling across many legal LMUL/SEW combinations.
- Important symbols/config: despite filename, visible code covers only loads (`vlse8/16/32/64.v`); instruction counts shrink where larger LMUL makes some encodings illegal/unrepresentable; latencies/throughputs scale dramatically from `8` to `512`.
- Dependencies/integration: depends on vector memory model, legality rules, and `vsetvli` state; resource checks show pressure on `VCQ` and especially `VL`, not `VA`.
- Risks/study notes: file is effectively a generated cost table; absence of store instructions suggests the name is historical or paired elsewhere, so avoid inferring store coverage from this file alone.
