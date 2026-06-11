# Research: sources/llvm-project/llvm/test/TableGen/foreach-eval.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-eval.td`
Evaluation test for `!foreach` on DAGs, lists, and list-of-DAG/list-of-list contexts. Classes `D`, `I`, `J1`, and `J2` combine `!foreach` with `!subst` and nested traversal, checking structural transformation results. Risk focus is correct per-element substitution without type loss.
