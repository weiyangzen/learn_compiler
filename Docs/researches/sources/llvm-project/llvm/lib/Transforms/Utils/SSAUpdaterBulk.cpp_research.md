# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SSAUpdaterBulk.cpp

Source group: `group-006695-f855aeac6683`
Grouped report: `Docs/researches/groups/group-006695-f855aeac6683_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SSAUpdaterBulk.cpp`

- Purpose: bulk SSA repair utility that rewrites many symbolic variables/usages at once, inserts required PHIs, then optionally simplifies and deduplicates the new PHIs.
- Core entry points:
  - `SSAUpdaterBulk::AddVariable`, `AddAvailableValue`, `AddUse` build per-variable rewrite state.
  - `RewriteAllUses(DominatorTree *, SmallVectorImpl<PHINode *> *)` computes live-in regions, IDF blocks, inserts PHIs, computes reaching values, and patches uses.
  - `RewriteAndOptimizeAllUses(DominatorTree &)` runs rewrite, then `simplifyPass` and `deduplicatePass`.
- Important helpers/configuration:
  - `getUserBB(Use *)` resolves the effective use block, with PHI uses mapped to the incoming predecessor.
  - `ComputeLiveInBlocks(...)` walks predecessors from use blocks, stopping at defining blocks.
  - `BBValueInfo` caches per-block `LiveInValue` / `LiveOutValue`.
  - `EliminateNewDuplicatePHINodes` removes structurally identical new PHIs, preferring existing PHIs where possible.
- Dependencies:
  - Dominance and PHI placement via `DominatorTree`, `ForwardIDFCalculator`, `PredIteratorCache`.
  - IR construction via `IRBuilder`, simplification via `simplifyInstruction`.
  - Uses LLVM RAUW notification path `ValueHandleBase::ValueIsRAUWd` before `Use::set`.
- Integration role: utility for transforms that already know where values are available and which uses must be rewritten, but want LLVM to rebuild SSA form and clean up trivial PHIs afterward.
- Risks / invariants:
  - Assumes `Var` indices are valid and uses are instruction uses.
  - `ComputeValue` relies on dominator-tree reachability and climbs immediate dominators; unreachable cases become `undef`.
  - `BBInfos.reserve(...)` is relied on to avoid map growth while storing `BBValueInfo *` on a stack; the comment explicitly treats pointer stability as an assumption.
  - Duplicate-use suppression is by `SmallPtrSet<Use *>`, so exact `Use *` identity matters.
  - Debug-only `PHIAreRefEachOther` asserts new PHIs do not mutually reference each other except self-references.
- Study notes:
  - The implementation is effectively “IDF + lazy value materialization.”
  - Optimization is intentionally post-pass: simplifying PHIs immediately would require updating cached `BBValueInfo` references.
