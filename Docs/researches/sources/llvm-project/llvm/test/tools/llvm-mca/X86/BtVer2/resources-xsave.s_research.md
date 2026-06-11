# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-xsave.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-xsave.s`
- Purpose: minimal resource-model check for XSAVE/XRSTOR-family state-management instructions plus `xgetbv`/`xsetbv`.
- Important configuration: `-instruction-tables` on BtVer2; all five instructions are expected as single-uop, latency-`100`, side-effecting operations, with memory forms marked load/store as appropriate.
- Dependencies and integration: validates that these special architectural-state instructions are recognized and classified by `llvm-mca` under BtVer2 rather than rejected or mis-modeled.
- Risks: the checks are intentionally coarse. If LLVM later gives these instructions richer scheduling or different side-effect/resource modeling, this file will fail even if the new model is better.
- Study notes: resource pressure is only split across `JALU0/JALU1`, so the test is mostly about instruction presence, flags, and memory-side metadata, not nuanced execution-port behavior.
