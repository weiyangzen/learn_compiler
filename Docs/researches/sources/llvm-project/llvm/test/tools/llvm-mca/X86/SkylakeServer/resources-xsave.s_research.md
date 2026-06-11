# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-xsave.s

Source group: `group-007154-a144bd00c9c5`
Grouped report: `Docs/researches/groups/group-007154-a144bd00c9c5_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-xsave.s`

- Purpose: small dedicated regression test for XSAVE-family instructions: `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv`.
- Important visible configuration: same SKX `RUN` line, but the checked instructions are all state-management operations with `HasSideEffects (U)`. `xrstor/xrstors/xsave` are modeled as very large multi-uOp memory-touching operations, while `xgetbv` is comparatively cheap.
- Dependencies/integration role: this isolates XSAVE/XRSTOR scheduling and classification from the huge general-purpose x86 file, making regressions in extended-state handling easier to spot and attribute.
- Risks/study notes: the checked `MayLoad/MayStore` flags are intentionally part of the contract and include non-obvious cases, so this file is as much about classification as throughput. Because these are privileged/stateful instructions, the numbers should be read as llvm-mca model outputs, not as simple “instruction cost” facts.
