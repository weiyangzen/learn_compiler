# Research: sources/llvm-project/llvm/test/TableGen/listflatten.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/listflatten.td`
Positive `!listflatten` test across several nesting depths. `Flatten` builds nested lists through `!foreach`, flattens fully and partially, and checks that already-flat string lists are unchanged. This is the core flattening semantics test.
