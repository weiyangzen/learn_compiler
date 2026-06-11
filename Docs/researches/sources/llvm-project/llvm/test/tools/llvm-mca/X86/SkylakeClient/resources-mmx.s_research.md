# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-mmx.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-mmx.s`
This file exercises legacy MMX on Skylake: `emms`, scalar moves, packs, adds/subs, logical ops, comparisons, shifts, multiply variants, unpacks, and XOR. Important symbols include `emms` and MMX/XMM crossing operations; the checks show MMX arithmetic is often simple, while `emms` is modeled as a heavy side-effecting 10-uOp instruction and MMX stores frequently carry store-side effects. Integration role is to keep old MMX scheduling definitions from regressing despite modern code rarely using them. Risk/study note: legacy ISA support tends to be under-tested elsewhere, so this file is valuable, but some side-effect markings (`movd %mm0,(%rax)` vs `movq`) need careful interpretation when changing models.
