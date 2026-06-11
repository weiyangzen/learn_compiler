# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ExtractGV.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ExtractGV.cpp`
- Purpose: keeps or deletes selected global values while making the remaining cross-module references link-safe.
- Important symbols/configuration: `makeVisible()` rewrites linkage/visibility, `ExtractGVPass` stores target names in `Named`, and `run()` handles globals, functions, aliases, and ifuncs separately.
- Dependencies/integration: module-only transform using IR container APIs; for deleted aliases/ifuncs it synthesizes replacement declarations of matching type and RAUWs old users.
- Risks/study notes: behavior differs by `deleteStuff` and `keepConstInit`; `linkonce*` is promoted to `weak*` to prevent dropping referenced symbols. The pass always returns `PreservedAnalyses::none()`, reflecting broad IR mutation.
