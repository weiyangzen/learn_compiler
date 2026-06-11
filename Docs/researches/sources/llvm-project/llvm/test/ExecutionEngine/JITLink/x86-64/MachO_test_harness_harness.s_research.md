# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_test_harness_harness.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_test_harness_harness.s`
Purpose: harness object for `-harness` testing. `_main` calls public and private functions from the test object, locally defines interposing replacements, and stores addresses observed by the harness; checks assert harness/test agreement on interposed symbol addresses. Integration role: validates harness linking semantics, private-symbol access, interposition, and ignoring dead unresolved externals in the tested object. Risk: specialized but central to JITLink’s test harness model.
