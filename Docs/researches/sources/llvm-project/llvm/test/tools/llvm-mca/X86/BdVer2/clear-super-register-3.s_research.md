# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-3.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-3.s`
- Purpose: tests that `movss`/`movsd` zero the high bits of the XMM destination, so a following `addps` can proceed without waiting for an earlier `sqrtss`/`sqrtsd` result in the same register.
- Important configuration: two `LLVM-MCA` regions, each run on `bdver2` with timeline checks; comments cite AMD Family 15h partial-register-write behavior.
- Important symbols/data: region 0 is `sqrtss; movss (%eax), %xmm0; addps %xmm0,%xmm0`; region 1 mirrors it with `sqrtsd/movsd`. Both expect identical totals and timelines, with `movs{s,d}` latency `5`, throughput `1.50`, and `addps` not serialized behind the sqrt.
- Dependencies/integration: another register-dependency regression, this time for scalar SSE load-to-XMM instructions that explicitly clear upper lanes.
- Risks: scalar/vector lane semantics are easy to model incorrectly, especially when mixing scalar FP producers with packed consumers. The identical expected behavior for `movss` and `movsd` is itself part of the regression surface.
- Study notes: the comments define the point precisely: `addps` should depend on the scalar move, not the long-latency sqrt. The timeline is the proof.
