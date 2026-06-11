# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/simple-test.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/simple-test.s`
- Purpose: baseline smoke test for BdVer2 `llvm-mca` output using a single `add` repeated 100 times.
- Important configuration: `-iterations=100`; checks cover headline metrics, instruction info, resource list, and a simple even split across `PdEX0/PdEX1`.
- Important symbols/data: `addl %edi, %eax` is modeled as 1 uop, latency 1, throughput 1.0.
- Dependencies/integration: this is the simplest end-to-end regression for the BdVer2 CPU model and output formatting.
- Risks/study notes: low diagnostic value for subtle regressions, but very good at catching gross breakage in scheduling data, dispatch accounting, or output layout.
