# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/rcu-statistics.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/rcu-statistics.s`
Purpose: verifies Retire Control Unit reporting with one long `vsqrtps` followed by 15 `vaddps`. Important configuration is `-retire-stats -resource-pressure=false`; the file checks retire histograms and ROB usage rather than per-resource pressure. Integration role is retire/ROB report regression coverage; risk is purely tied to output format and retire-model tuning.
