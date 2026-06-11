# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lwp.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lwp.s`
Purpose: covers AMD Light Weight Profiling instructions `llwpcb`, `lwpins`, `lwpval`, and `slwpcb`. Important expected behavior is identical across all forms: `1 uOp / 100 cyc / 0.33 RT`, marked `MayLoad`, `MayStore`, and side-effecting, with even SBPort0/1/5 pressure. Integration role: keeps rarely used profiling instructions represented in the generic tables. Risk: these are special-purpose instructions with sparse real-world use, so failures are likely from metadata/decoder maintenance rather than deliberate performance retuning.
