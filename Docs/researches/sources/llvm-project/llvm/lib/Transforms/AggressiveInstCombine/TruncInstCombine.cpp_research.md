# Research: sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/TruncInstCombine.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/TruncInstCombine.cpp`
- Purpose: implements graph-wide bitwidth reduction for expressions post-dominated by a `trunc`, replacing a wide DAG with an equivalent narrower DAG when legal and profitable.
- Important symbols: `getRelevantOperands`, `TruncInstCombine::buildTruncExpressionGraph`, `getMinBitWidth`, `getBestTruncatedType`, `getReducedOperand`, `ReduceExpressionGraph`, `run`; statistics `NumExprsReduced` and `NumInstrsReduced`.
- Dependencies: `KnownBits`, `ConstantFolding`, `DataLayout`, `DominatorTree`, `IRBuilder`, and analysis helpers exposed through `AggressiveInstCombineInternal.h`.
- Integration role: this is an internal subpass invoked first by `runImpl()` in `AggressiveInstCombine.cpp`; it specializes in whole-expression narrowing rather than local algebraic combines.
- Risks: only a limited opcode set is supported; PHIs require careful two-phase reconstruction; vector cases are intentionally more conservative to avoid introducing illegal/suboptimal vector types; shift/udiv/urem nodes can force bailout if minimum safe width reaches the original width.
- Study notes: the key workflow is: build candidate graph, reject if users escape, compute minimum safe width from trunc demand plus known-bits/sign-bits constraints, rebuild narrowed graph, then erase the old graph in reverse order.
