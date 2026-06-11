# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rcu-statistics.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rcu-statistics.s`
Enables `-retire-stats` for one long `vsqrtps` followed by many `vaddps`. It verifies retire-control-unit histograms and ROB occupancy numbers under head-of-line blocking, so it integrates the retire model with normal scheduling rather than only checking execution resources.
