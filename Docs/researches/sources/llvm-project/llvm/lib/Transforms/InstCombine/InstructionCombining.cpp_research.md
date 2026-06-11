# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstructionCombining.cpp

Source group: `group-006663-a71c777b3482`
Grouped report: `Docs/researches/groups/group-006663-a71c777b3482_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstructionCombining.cpp`
Core implementation of LLVM’s `instcombine` function pass: a worklist-driven, CFG-preserving canonicalization/simplification engine that rewrites IR into fewer or more canonical instructions, iterating to fixpoint. This file is the central dispatcher and host for many cross-cutting folds rather than one narrow opcode family. It also wires both new PM (`InstCombinePass`) and legacy PM (`InstructionCombiningPass`) entrypoints.

Important symbols/configuration:
- `STATISTIC(...)` counters and `DEBUG_COUNTER(VisitCounter)` track iteration counts, combines, folds, reassociation/factorization, DCE, sinking, and debug-limited visitation.
- CLI/config flags: `EnableCodeSinking`, `MaxSinkNumUsers`, `MaxArraySize`, `MaxAllocSiteRemovableUsers`, `ShouldLowerDbgDeclare`; all materially affect profitability/safety scope.
- `InstCombiner::targetInstCombineIntrinsic` and demanded-bits/vector-elts helpers delegate target-specific intrinsic combines via `TTIForTargetIntrinsicsOnly`.
- `InstCombinerImpl` methods implement most transforms: associative/commutative reassociation, distributive-law factoring/expansion, select/phi sinking/folding, GEP canonicalization, vector-binop reshaping, alloc/free simplification, switch/branch cleanup, `freeze` motion, overflow-intrinsic extraction, landingpad clause cleanup.
- `combineInstructionsOverFunction()` is the iteration driver: lower dbg.declare, build `InstCombinerImpl`, prepare worklist, run until no change or iteration limit, optionally verify fixpoint.
- `prepareWorklist()` does early constant folding, operand constant folding, dead-code pruning, dead-edge marking, unreachable-block cleanup, alias-scope decl cleanup, then seeds the worklist in reverse so visitation is roughly top-down.
- `run()` is the main combine loop: deferred-DCE, optional sinking, `visit(*I)`, RAUW/insert/erase bookkeeping, and worklist maintenance.

Dependencies and analysis coupling:
- Heavy reliance on LLVM IR + analysis stack: `DataLayout`, `AssumptionCache`, `AliasAnalysis`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, optional `BFI/BPI/PSI`, plus `LastRunTrackingAnalysis`.
- Many folds are gated by helper analyses like `simplifyBinOp`, `computeKnownBits`, `willNotOverflow`, `isKnownNonNegative`, `isSafeToSpeculativelyExecuteWithVariableReplaced`, `lowerObjectSizeCall`, `getInitialValueOfAllocation`, and debug-info utilities.
- Integration with branch probabilities and profile metadata is explicit when swapping branch/select semantics.
- Debug-info correctness is a first-class concern: lowering `dbg.declare`, salvaging/sinking debug records, `replaceAllDbgUsesWith`, `ConvertDebugDeclareToDebugValue`, and guarded metadata fixes via `ProfcheckDisableMetadataFixes`.

Integration role:
- This file is the orchestration layer for instruction combining across the IR. It normalizes IR shapes that later passes expect (`ptradd`/canonical GEP forms, folded selects/phis, narrowed math, simplified overflow tests, canonical branch predicates), removes dead/unreachable code without changing CFG structure, and exposes downstream optimization opportunities while preserving analysis validity where possible.
- It also handles pass-manager plumbing, preservation declarations, and skip-fast-path via `LastRunTrackingAnalysis`.

Risks/correctness sensitivities visible here:
- Many transforms depend on exact poison/undef and nowrap semantics; the file frequently drops flags conservatively (`ClearSubclassDataAfterReassociation`, `dropPoisonGeneratingFlags`, `dropUBImplyingAttrsAndMetadata`) to avoid miscompiles.
- Sinking is intentionally narrow: forbidden for EH/control-flow-sensitive ops, allocas, convergent calls, visible writes, unsafe loads, or multi-block/multi-user cases.
- GEP rewrites are heavily constrained by address spaces, index widths, `inbounds`/`nuw`/`nusw`, scalable types, and constant-offset reasoning.
- Integer<->FP promotion folds are guarded by representability and overflow checks; signed-vs-unsigned handling is subtle.
- `freeze` transforms try to contain poison propagation but can affect optimization latitude; this code is careful about recurrence structure, one-use constraints, and shuffle-specific exceptions.
- Debug-info maintenance is complex and called out by comments as imperfect in places, especially around store deletion, sinking, and assignment tracking.
- Unreachable/dead-edge handling avoids CFG mutation but still rewrites PHI inputs and interior instructions to poison, so dominance assumptions are central.

Study notes:
- The most important “framework” routines to understand first are `prepareWorklist()`, `run()`, `combineInstructionsOverFunction()`, and the pass entrypoints.
- Then study the fold families by theme: associative/distributive transforms, select/phi folding, GEP/ptr arithmetic canonicalization, vector-binop reshaping, memory-allocation cleanup, terminator simplifications, and `freeze`/overflow-extract handling.
- This file is a catalog of legality-first local rewrites; profitability is usually secondary and encoded via one-use checks, target legality (`DataLayout`/TTI), and speculative-execution guards.
