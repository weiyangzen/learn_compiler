# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clwb.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clwb.s`
Purpose: checks `clwb (%rax)` modeling. The file expects a much lighter model than `clflushopt`: `1 uOp / 5 cyc / 0.50 RT`, still marked `MayLoad`, `MayStore`, and side-effecting, with pressure only on SBPort23 load resources. Integration role: distinguishes cache-line write-back from flush in the generic scheduler tables. Study note: because the test is tiny, any change to side-effect flags or load/store annotations is immediately visible.
