# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-popcnt.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-popcnt.s`
- Purpose: checks `popcnt` timing/resource modeling for 16/32/64-bit register and memory-source forms.
- Important configuration: Sandy Bridge `llvm-mca` run; register forms are `1` uOp, `3` latency, `1.00` throughput, while memory forms are `2` uOps, `9` latency, and marked `MayLoad`.
- Dependencies and integration: depends on correct instruction-table entries for scalar POPCNT and on the resource model routing the computation through `SBPort1`, with memory variants additionally using `SBPort23`.
- Risks: tiny test surface means it is precise but narrow. It validates cost symmetry across widths, so any future width-specific change would require deliberate test updates rather than accidental drift.
- Study notes: this is a clean example of the usual llvm-mca pattern “same execution pipe across widths; memory source just adds load cost”.
