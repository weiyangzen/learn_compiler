# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-store-throughput.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-store-throughput.s`
Purpose: six code regions benchmark mixed store/load throughput for byte, word, dword, qword GPR ops plus MMX `movd` and XMM `movaps`. Important config includes `-scheduler-stats -dispatch-stats`; the checks cover stall causes, queue occupancy, resource pressure, and timelines, with MMX/XMM regions slower and more FPU-heavy than plain GPR forms. Integration is both throughput-model and report-surface coverage; risk is high brittleness because exact queue counts and stat formatting are asserted.
