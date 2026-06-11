# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vbroadcast-operand-latency.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vbroadcast-operand-latency.s`
- Purpose: latency-chain test for address-generation feeding `vbroadcastss` memory operand.
- Important configuration: `-timeline -timeline-max-iterations=3`; checks combine steady-state stats with timeline evidence across several iterations.
- Important symbols/data: `leaq 8(%rsp, %rdi, 2), %rax` is modeled as 1 uop / latency 2; `vbroadcastss (%rax), %ymm0` is 2 uops / latency 6. Resource pressure shows both load ports plus vector/FPU resources, and the timeline demonstrates the address dependency carrying into the broadcast.
- Dependencies/integration: targets operand-readiness handling in `llvm-mca`, not just standalone instruction cost tables.
- Risks/study notes: useful for studying memory-address dependency timing; failures likely indicate operand-latency plumbing or memory-op decomposition regressions rather than simple port-map changes.
