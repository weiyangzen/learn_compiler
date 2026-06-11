# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/xop-super-registers-1.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/xop-super-registers-1.s`
- Purpose: dependency-chain/timeline test for super-register interaction between a YMM producer and an XOP/XMM `vfrczpd` write into `%xmm2`, followed by later YMM consumers of `%ymm2`.
- Important configuration: `-timeline -timeline-max-iterations=2`; repeated block exposes steady-state overlap and rename/retire behavior.
- Important symbols/data: the chain is `vmulps -> vfrczpd %xmm1,%xmm2 -> vmulps %ymm2,...`; `vfrczpd` is 2 uops, latency 10, throughput 2.0, and is the unusual instruction in the chain. Timeline/average-wait lines show it creates long downstream waits and substantial WB-to-retire delay.
- Dependencies/integration: specifically probes whether partial-register/super-register dependencies are handled when an XMM write feeds later YMM consumers on BdVer2.
- Risks/study notes: this is a hazard-oriented regression. The distinction between `%xmm2` and `%ymm2` is the whole point; avoid reading it as a generic throughput benchmark.
