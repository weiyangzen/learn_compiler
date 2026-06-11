# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdrand.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdrand.s`
Purpose: checks `rdrand` in 16/32/64-bit destination forms. Important expected behavior is uniformly `1 uOp / 100 cyc / 0.33 RT`, side-effecting, with equal SBPort0/1/5 pressure and no explicit memory flags. Integration role: preserves special handling for hardware RNG instructions in llvm-mca. Risk: the model says nothing about success/failure flags or retry behavior; only scheduler metadata is under test.
