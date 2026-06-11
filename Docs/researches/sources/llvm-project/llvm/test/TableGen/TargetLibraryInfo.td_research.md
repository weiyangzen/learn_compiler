# Research: sources/llvm-project/llvm/test/TableGen/TargetLibraryInfo.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/TargetLibraryInfo.td`
Backend test for `-gen-target-library-info`. `TargetLibCall` records (`cosf`, `sinf`, `fmaxf`, `printf`, `cabs`) check enum generation, string-table packing, ABI declarations, and signature-table encoding after including `TargetLibraryInfoImpl.td`. This is integration-critical because generated library-call IDs and signatures feed optimizer/library-call reasoning.
