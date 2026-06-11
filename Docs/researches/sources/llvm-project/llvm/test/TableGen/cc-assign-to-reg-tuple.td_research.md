# Research: sources/llvm-project/llvm/test/TableGen/cc-assign-to-reg-tuple.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cc-assign-to-reg-tuple.td`
Calling-convention backend test for `CCAssignToRegTuple`. It uses tuple names from `reg-with-subregs-common.td` to allocate scalar, pair, quad, and full-vector tuples, and includes negative cases for undefined tuple strings and direct tuple-record use. This is ABI-relevant: it locks down tuple-based physical-register assignment codegen.
