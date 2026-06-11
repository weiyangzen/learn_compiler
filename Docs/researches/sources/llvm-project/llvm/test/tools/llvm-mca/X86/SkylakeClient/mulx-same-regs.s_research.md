# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-same-regs.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/mulx-same-regs.s`
- Purpose: companion PR51495 regression for the case where both MULX destinations are the same register; comment states that the architectural result should be the high half.
- Important configuration: two `LLVM-MCA` regions, Skylake, `-timeline -iterations=2`.
- Important symbols/content: `mulxl %eax, %eax, %eax` and `mulxq %rax, %rax, %rax`, each checked in its own region. Both regions show slightly longer total cycles / wait than the low-result reuse test.
- Dependencies/integration: validates `llvm-mca`’s register-dependency selection when both explicit outputs alias. This is not a throughput-only issue; it is about choosing the correct produced value for subsequent dependency timing.
- Risks: destination aliasing is a classic corner case for instruction semantics tables. A model that treats the shared register as the low half instead of the final architectural high half would schedule dependent uses too early.
- Study notes: the difference from `mulx-lo-reg-use.s` is semantically important even though the assembly looks similar; this file documents the “same register means high-half wins” rule.
