# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-pclmul.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-pclmul.s`
- Purpose: targeted test for carry-less multiply `pclmulqdq` in register and memory forms.
- Important symbols/config: expected as 1 uOp / 6-cycle latency / 1.0 throughput for reg form, with memory form adding one load uOp and 6 more cycles.
- Dependencies/integration: covers crypto-relevant SSE instruction scheduling and SKX port-5 usage.
- Risks/study notes: very small file but high signal: if PCLMUL scheduling changes, this should fail immediately without noise from unrelated opcodes.
