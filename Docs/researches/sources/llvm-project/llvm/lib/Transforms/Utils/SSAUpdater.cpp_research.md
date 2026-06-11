# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SSAUpdater.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SSAUpdater.cpp`
Purpose: generic helper for repairing SSA after unstructured rewrites, plus `LoadAndStorePromoter` for turning per-block load/store sets into SSA values.

Important symbols/configuration: `SSAUpdater` stores per-block available values in `AvailableValsTy`; `Initialize()`, `AddAvailableValue()`, `GetValueAtEndOfBlock()`, `GetValueInMiddleOfBlock()`, `RewriteUse()`, and `RewriteUseAfterInsertions()` are the main API. It reuses existing equivalent PHIs via `IsEquivalentPHI()` before creating new ones. `SSAUpdaterTraits` plugs into `SSAUpdaterImpl`.

Dependencies/integration: depends on CFG predecessor/successor iteration, PHI simplification, debug-value rewriting, and the templated `SSAUpdaterImpl`. `LoadAndStorePromoter::run()` groups uses by block, resolves intra-block ordering manually, then uses `SSAUpdater` for cross-block live-ins.

Risks: `GetValueInMiddleOfBlock()` assumes one logical SSA name and may create PHIs even in awkward CFGs; unreachable blocks get poison live-ins; duplicate-PHI search is local and bounded by structure rather than a deep global canonicalization. Debug updates only apply where block-local value availability is known.

Study notes: the split between intra-block reasoning and cross-block SSA construction is the key design point. `RewriteUseAfterInsertions()` differs from `RewriteUse()` by resolving non-PHI users at block end, which matters after new defs were inserted.
