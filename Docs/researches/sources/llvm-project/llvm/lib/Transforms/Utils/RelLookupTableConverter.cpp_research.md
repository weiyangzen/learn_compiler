# Research: sources/llvm-project/llvm/lib/Transforms/Utils/RelLookupTableConverter.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/RelLookupTableConverter.cpp`
Purpose: rewrites certain absolute pointer lookup tables into relative-offset tables plus `llvm.load.relative`, improving PIC-friendliness.

Important symbols/configuration: `LookupTableInfo` captures the computed variable index and table elements; `shouldConvertToRelLookupTable()` enforces a strict pattern: constant local `GlobalVariable`, one GEP user, one load user, 64-bit pointer elements, affine `GV + stride*index`, and all elements must be constant offsets from local constant globals. AArch64 and Darwin x86 targets force unnamed-addr dropping on targets to avoid known linker/backend issues.

Dependencies/integration: uses `ConstantFoldLoadFromConst`, `collectOffset()`, `IsConstantOffsetFromGlobal()`, target triple checks, and `TargetTransformInfo::shouldBuildRelLookupTables()`. The pass preserves CFG analyses when it changes IR.

Risks: deliberately rejects many real-world cases: multiple users, non-64-bit pointers, mutable targets, non-local/dso-preemptible symbols, constant-expression users, or unsupported addressing patterns. It returns `false` for the whole module if the first non-declaration function’s TTI says not to build relative tables.

Study notes: conversion inserts a new global `.rel` table of `i32` offsets and replaces `load (gep table, idx)` with `llvm.load.relative(table.rel, idx<<2)`. Original tables are erased afterward.
