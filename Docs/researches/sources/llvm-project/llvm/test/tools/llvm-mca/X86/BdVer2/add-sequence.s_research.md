# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/add-sequence.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/add-sequence.s`
- Purpose: minimal dependency-chain test for `bdver2`, showing how three scalar `addl` instructions pipeline when the third depends on the second.
- Important configuration: `llvm-mca -mcpu=bdver2 -iterations=1000 -timeline`; checks include instruction metrics, Bulldozer-family resource names, and a multi-iteration timeline.
- Important symbols/data: the sequence `add %eax,%ecx; add %esi,%eax; add %eax,%edx` yields `1` uOp / `1` latency / `1.00` throughput per instruction, block throughput `3.0`, and pressure only on `PdEX0`/`PdEX1`.
- Dependencies/integration: validates BdVer2 ALU scheduling/resources and timeline depiction of a short integer dependency chain over repeated iterations.
- Risks: small but very sensitive test; any change in ALU port balancing, latency, or dependency scheduling immediately changes total cycles and the hand-checked timeline.
- Study notes: the first two adds are independent of each other, but the third consumes `%eax` from the second. The timeline is useful as a baseline for reading later BdVer2 dependency-breaking tests.
