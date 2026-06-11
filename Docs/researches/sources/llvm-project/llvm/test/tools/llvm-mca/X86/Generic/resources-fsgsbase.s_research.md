# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fsgsbase.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fsgsbase.s`
Purpose: tests `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32/64-bit forms. Important model metadata is extreme latency (`100`) with `0.33` throughput, `MayLoad`, `MayStore`, and side effects for every form, plus equal pressure on SBPort0/1/5. Integration role: makes sure privileged/system-ish base-register ops are not treated like ordinary integer moves. Study note: the uniform model across read vs write forms is a simplification of the generic tables rather than a statement about detailed hardware timing.
