# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-eraseroot.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-eraseroot.td`
Purpose: verifies match-table emission for a rule whose only action is `GIEraseRoot`. Key rule `Test0` matches `G_STORE` and must lower to `GIR_EraseRootFromParent_Done`. Role: confirms builtin lowering into the generated matcher bytecode. Study note: this is the simplest end-to-end `GIEraseRoot` emission case.
