# Research: sources/llvm-project/llvm/test/TableGen/dag-pattern-crash-on-set.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-pattern-crash-on-set.td`
Negative DAG-isel test for illegal use of `set` in input patterns. `CrashPat` should produce a clean “unknown node type 'set'” error instead of crashing. It guards matcher parser robustness.
