# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/DebugifyTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/DebugifyTest.cpp`

- Purpose: checks `debugify`/`check-debugify` behavior in `OriginalDebugInfo` mode when passes drop subprograms, locations, or debug variable records.
- Important symbols:
  - local legacy `FunctionPass`es: `DebugInfoDrop`, `DebugValueDrop`, `DebugInfoDummyAnalysis`.
  - `DebugifyCustomPassManager`, `createDebugifyModulePass`, `createCheckDebugifyModulePass`, `DebugInfoPerPass`.
  - legacy pass registration via `INITIALIZE_PASS_BEGIN/END`.
- Dependencies/configuration: uses legacy pass manager APIs, `Debugify.h`, parsed IR with existing debug metadata, and stderr capture from gtest internals.
- Integration role:
  - verifies the checker emits expected diagnostics for dropped `DISubprogram`, `DILocation`, and `dbg.value/dbg.declare`;
  - ensures a pass preserving debug info yields `PASS`.
- Risks:
  - tests compare substrings in stderr output, so diagnostic wording changes will fail them;
  - uses legacy PM, so it covers a different integration surface than new PM debugify paths.
- Study notes: the three tests partition failures cleanly: structural debug info loss, variable-record loss, and preservation. The custom passes are minimal examples of what the checker is meant to catch.
