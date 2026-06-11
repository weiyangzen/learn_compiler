# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-movbe.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-movbe.s`
Tests endian-swapping memory moves `movbe` for 16/32/64-bit load and store forms. The checked pattern is simple but important: loads are 2 uOps with load pressure, stores are 3 uOps with store-path pressure on ports 4/6/7 and an extra small port-9 component. Integration role is validation of combined byte-swap plus memory-access decomposition. Risk is that `movbe` can be mistakenly modeled as plain load/store plus ALU op with the wrong port mix.
