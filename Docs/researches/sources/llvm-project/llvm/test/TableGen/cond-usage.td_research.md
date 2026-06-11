# Research: sources/llvm-project/llvm/test/TableGen/cond-usage.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-usage.td`
Behavioral test that `!cond` returns the first true arm, not the last. `A<int x>` orders overlapping conditions and confirms `ten` wins over later `TEN`, while fallback `unknown` works. It is a core semantics lock.
