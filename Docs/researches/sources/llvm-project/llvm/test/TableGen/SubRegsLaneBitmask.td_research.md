# Research: sources/llvm-project/llvm/test/TableGen/SubRegsLaneBitmask.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SubRegsLaneBitmask.td`
Negative register-info test for lane-mask exhaustion. A `foreach` creates `sub0`..`sub64` with distinct offsets, and tblgen is expected to fail on `sub64` because lanemask bits run out. It guards resource-limit diagnostics in subregister lane-mask assignment.
