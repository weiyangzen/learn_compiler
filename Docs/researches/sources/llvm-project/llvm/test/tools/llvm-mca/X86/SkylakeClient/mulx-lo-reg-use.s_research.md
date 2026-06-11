# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-lo-reg-use.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-lo-reg-use.s`
- Purpose: validates repeated-register dependence behavior for register-source `mulx*` when the low result is reused as an input on the next iteration.
- Important configuration: two `LLVM-MCA` regions, `-timeline -iterations=2`, allowing loop-like carry behavior without a branch.
- Important symbols/content: region 0 uses `mulxl %eax, %eax, %ecx`; region 1 uses `mulxq %rax, %rax, %rcx`. Checks show 4-cycle latency and different uOp/resource counts between 32-bit and 64-bit forms.
- Dependencies/integration: relies on operand dependency modeling across iterations and correct interpretation of `mulx` outputs when source and low-destination overlap.
- Risks: easy area for false-dependency or wrong-result-half modeling bugs because BMI2 `mulx` has two explicit outputs and nonstandard flag behavior. The test only covers the low-result reuse case.
- Study notes: compare with `mulx-same-regs.s`; here low destination and source overlap, but the high destination remains separate.
