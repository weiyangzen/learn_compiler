# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-1.s`
Purpose: cross-CPU dependency test where `vdivps %xmm0, %xmm1, %xmm1` feeds `vaddps (%rax), %xmm1, %xmm1`. The file locks down total cycles, uOps, block throughput, full timelines, and average wait times across many Intel and AMD models, exposing how a memory op overlaps a long FP dependency. Risks/study notes: this is highly model-sensitive and effectively documents read-after-load penalties per backend.
