# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/bottleneck-analysis.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/bottleneck-analysis.s`
- Purpose: validates `-bottleneck-analysis` output on a loop-shaped floating-point/vector kernel for Skylake, including critical-path reconstruction and backend-pressure attribution.
- Important configuration: `llvm-mca -mcpu=skylake -bottleneck-analysis`; 100 iterations are simulated to expose steady-state loop behavior.
- Important symbols/content: labeled loop `.LBB0_4` with load, `vpermilps`, `vmulps`, chained `vfmadd*`, store, pointer increment, decrement, and `jne`. Checks cover throughput bottlenecks, dependency percentages, critical sequence, instruction tables, and resource pressure.
- Dependencies/integration: depends on loop-carried dependency tracking (`addq $16, %rax` feeding the next load), register dependency analysis through the FMA chain, and Skylake port model (`SKLPort0/1/5/6` emphasis).
- Risks: highly coupled to current latency/throughput numbers and the exact critical-sequence printer. The test assumes no memory-dependency bottleneck and strong register-chain dominance; model adjustments could invalidate percentages while leaving qualitative behavior unchanged.
- Study notes: this is one of the clearest examples here for how `llvm-mca` explains performance, not just raw tables. The visible hot path is the serialized FMA/dataflow chain plus loop-carried address generation.
