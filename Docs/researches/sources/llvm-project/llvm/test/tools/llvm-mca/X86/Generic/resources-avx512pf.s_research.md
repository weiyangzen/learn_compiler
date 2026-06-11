# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512pf.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512pf.s`
Purpose: checks `llvm-mca` handling of AVX-512 prefetch gather/scatter opcodes `vgatherpf*` and `vscatterpf*`. Important symbols are the 16 prefetch instructions, all using indexed memory operands plus a required mask register `{k1}`, and the expected `HasSideEffects (U)` markers alongside both `MayLoad` and `MayStore`. Integration role: this ensures the Generic X86 model treats these prefetch-like instructions as side-effecting memory operations rather than ordinary pure vector ALU instructions. Risks: this test encodes a subtle semantic contract: although these are prefetches, MCA is expected to report both load/store flags and side effects, so refactors in instruction descriptors can easily break it. Study notes: every opcode is modeled uniformly as 1 uOp, 5-cycle latency, 0.50 throughput, with pressure only on the load-store ports `SBPort23`, making this file mainly about semantic flags and resource placement rather than opcode-specific timing diversity.
