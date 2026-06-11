# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/add-sequence.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/add-sequence.s`
Purpose: BtVer2 dependency-chain throughput/timeline test for a short three-instruction integer add sequence.

Important configuration/symbols:
- `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=btver2 -iterations=1000 -timeline`
- Sequence:
- `add %eax, %ecx`
- `add %esi, %eax`
- `add %eax, %edx`

Dependencies/integration:
- Depends on BtVer2 ALU scheduling and timeline machinery.
- Integrates as a simple chain/overlap benchmark that exposes how dependent and independent adds pipeline over many iterations.

Risks:
- Small scheduler-model changes can alter the timeline and average wait stats without changing the basic 1-uOp/1-cycle instruction records.
- Because the first and third instructions both depend on `%eax` transitively through the middle op, this is a compact but sensitive dependency test.

Study notes:
- All three adds are modeled identically: 1 uOp, 1-cycle latency, 0.5 throughput.
- Aggregate throughput settles near dispatch width 2, but block reciprocal throughput is `1.5` cycles for the 3-op group.
- Resource pressure splits evenly across `JALU0` and `JALU1`.
- Timeline/average-wait sections are the main value: they show queue buildup and dependency staggering across steady-state iterations.
