# Research: sources/llvm-project/llvm/test/TableGen/cond-inheritance.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-inheritance.td`
Inheritance propagation test for `!cond`. `getInt`, `I1`, and `I2` ensure a conditional value computed in a helper class remains resolved through one more inheritance layer. It guards lazy-evaluation/state propagation bugs.
