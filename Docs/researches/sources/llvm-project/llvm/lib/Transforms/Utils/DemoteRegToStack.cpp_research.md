# Research: sources/llvm-project/llvm/lib/Transforms/Utils/DemoteRegToStack.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/DemoteRegToStack.cpp`
- Purpose: converts SSA values back to memory by spilling an instruction result or PHI result to an `alloca`, enabling later CFG surgery without SSA constraints.
- Important symbols: `DemoteRegToStack`, `DemotePHIToStack`.
- Key behavior: allocates an entry-block (or caller-specified) stack slot, inserts loads before each use, inserts stores after the defining instruction or along predecessor edges, and splits critical edges for `invoke`/`callbr` so stores have legal insertion points.
- Dependencies: IR CFG helpers such as `SplitCriticalEdge`, `isCriticalEdge`, `GetSuccessorNumber`, and EH-aware placement around `invoke`, `callbr`, `catchswitch`.
- Integration role: classic utility used by reg2mem-style simplification and transforms that temporarily abandon SSA to ease restructuring.
- Risks: this is semantically intrusive and pessimal for optimization. EH/terminator cases are tricky, and volatile reload choice is caller-controlled only for `DemoteRegToStack`. The code assumes certain unsupported cases are unreachable or pre-split.
- Study notes: compare instruction demotion vs PHI demotion: instruction demotion rewrites uses first, then stores the produced value; PHI demotion stores on each incoming edge and replaces the PHI with reloads.
