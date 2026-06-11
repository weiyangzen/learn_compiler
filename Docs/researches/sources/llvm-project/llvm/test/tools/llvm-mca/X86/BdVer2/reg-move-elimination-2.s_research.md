# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-2.s`
Purpose: extends move-elimination coverage across MMX and many legacy SSE move spellings after zero idioms (`pxor`, `xorps`). The long chain `movq/movaps/movups/movapd/movupd/movdqa/movdqu` checks that these encodings stay in the FPU PRF domain and preserve predictable timeline/resource behavior. Integration role is encoding-coverage regression; risk is that many semantically similar encodings are asserted separately, so minor backend grouping changes cause wide fallout.
