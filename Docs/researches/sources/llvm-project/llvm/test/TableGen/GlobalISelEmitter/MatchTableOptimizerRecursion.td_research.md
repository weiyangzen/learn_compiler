# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerRecursion.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerRecursion.td`
Purpose: stresses recursive optimizer grouping over eight related load patterns split by element type, address form, and regclass. Integration role is confirming the optimizer keeps recursing into subgroups (`SwitchType`, shared load checks, then branch-specific RC/pointer checks); risk is suboptimal grouping or merging across incompatible regclasses.
