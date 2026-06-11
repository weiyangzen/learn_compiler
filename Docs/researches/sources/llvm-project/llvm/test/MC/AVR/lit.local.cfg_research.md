# Research: sources/llvm-project/llvm/test/MC/AVR/lit.local.cfg

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/lit.local.cfg`
Local lit config disables the AVR MC test subtree unless `"AVR"` is present in `config.root.targets`. It is integration glue for target-conditional test execution, with no logic beyond support gating.
