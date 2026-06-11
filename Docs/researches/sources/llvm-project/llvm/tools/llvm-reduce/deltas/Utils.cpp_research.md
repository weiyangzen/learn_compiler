# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/Utils.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Utils.cpp`
Shared helpers for reducers. `Verbose` is a global CLI flag; `getDefaultValue` chooses null/poison/`ConstantTargetNone` defaults based on type; `hasAliasUse` detects alias/ifunc users; `simpleSimplifyCFG` folds terminators, optionally merges blocks, and manually prunes unreachable blocks without invoking transforms that would aggressively exploit UB. Dependencies are IR constants, alias classes, CFG/local transform utilities. Risk/study note: `simpleSimplifyCFG` is intentionally conservative about UB-driven cleanup, which explains why many reducers call it instead of stronger canonicalizers.
