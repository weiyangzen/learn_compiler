# Research: sources/llvm-project/llvm/lib/Transforms/IPO/AlwaysInliner.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/AlwaysInliner.cpp`
- Purpose: implements LLVM’s always-inline-only module inliner, plus handling for `flatten` functions.
- Important symbols: `AlwaysInlineImpl()` drives both old and new pass managers; `TryInline` wraps `InlineFunction`, emits ORE remarks, and invalidates analyses; `NeedFlattening` triggers a local call-site worklist that recursively inlines callees into `flatten` functions; legacy/new PM pass wrappers are both present.
- Dependencies/integration: depends on AA, assumption cache, PSI, TLI, TTI, inline cost/advisor utilities, and module dead-function cleanup (`filterDeadComdatFunctions`); sits in IPO pipeline as a targeted early inliner.
- Risks: flattening avoids only direct recursion back to the root function and otherwise relies on standard inline viability checks; comdat cleanup is deferred and filtered carefully; presplit coroutines are skipped entirely.
- Study notes: unlike the general inliner, this pass is attribute-driven. The `flatten` path is broader than `always_inline`: it keeps chasing newly exposed call sites after each successful inline.
