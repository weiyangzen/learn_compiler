# Research: sources/llvm-project/llvm/test/TableGen/dag-subst.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-subst.td`
Regression test for `!subst` preserving DAG operator names. Record `a` substitutes `FPR32` with `FPR32_NEW` across a nested pattern and checks that the operator name `one_frag:$frg` survives. This protects source-to-source DAG rewrites used in pattern generation.
