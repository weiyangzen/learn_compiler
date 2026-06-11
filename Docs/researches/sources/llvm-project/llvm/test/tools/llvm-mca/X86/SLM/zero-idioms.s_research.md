# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/zero-idioms.s

Source group: `group-007131-0c199f9afded`
Grouped report: `Docs/researches/groups/group-007131-0c199f9afded_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/zero-idioms.s`
- Purpose: targeted SLM `llvm-mca` test for “zero idiom” and self-operation patterns, using richer outputs (`-timeline`, `-register-file-stats`) instead of only instruction tables.
- Important configuration: `-iterations=1 -timeline -register-file-stats` on Silvermont. This file checks totals, register-file mapping counts, per-instruction resources, timeline rows, and average wait statistics.
- Important symbols/data:
  - Scalar zeroing idioms: `sub reg, reg`, `xor reg, reg`.
  - SIMD/MMX self-ops: `pcmpgt* reg, reg`, `psub* reg, reg`, `pandn reg, reg`, `pxor`, `xorps/xorpd`, and AVX `vpandn`.
  - One invalid instruction form is commented out (`pcmpgtq %mm2, %mm2`), documenting ISA constraints in-place.
- Dependencies/integration: depends on llvm-mca’s timeline engine, register renaming statistics, and SLM scheduler model. It also depends on X86 printer normalization in the timeline output.
- Integration role: checks not just static costs but dynamic queueing/retirement behavior for a compact dependency-heavy block. It shows how self-ops are modeled in the machine simulator, not just their table entries.
- Risks: this test is more fragile than pure table tests because timeline formatting, queue timing, and register-file accounting can change from unrelated simulator work. It also shows that some supposed “zero idioms” are not modeled as free/eliminated on SLM.
- Study notes:
  - Scalar `xor/sub reg, reg` still consume 1 uOp with normal latency in the model.
  - Several self-vector ops are cheap, but `pcmpgtq` and `psubq` stand out as much more expensive.
  - The timeline and wait-time sections are the key value here: they reveal scheduling bottlenecks and rename pressure, not just nominal instruction costs.
