# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-3.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/reg-move-elimination-3.s`
Purpose: AVX/VEX-coded analogue of the previous file using `vmov*` forms only. The file checks the same rename/accounting theme but with slightly different mapping totals (18 created, 15 max used) and clean FPU-only PRF usage. Integration role is VEX-specific move-elimination coverage; study note: “elimination” here is mostly about rename/mapping behavior, since the ops still have visible 1-cycle/1-uop report entries.
