# Research: sources/llvm-project/llvm/test/TableGen/Common/reg-with-subregs-common.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/Common/reg-with-subregs-common.td`
Purpose: large shared generator for subregister/tuple stress tests. Key machinery is `Indexes<N>`, auto-generated `sub#` and composed subreg indices with `CoveringSubRegIndices`, 256 scalar regs, and tuple classes from `GPR64` through `GPR1024`. Role: produces dense tuple/subreg topologies for downstream register-info tests. Risk/study note: the heavy use of `foreach`, `foldl`, `decimate`, and optional namespace wrapping makes this a good study file for complex TableGen metaprogramming.
