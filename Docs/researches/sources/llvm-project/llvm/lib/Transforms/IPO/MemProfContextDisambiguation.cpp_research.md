# Research: sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp/chunk-076de50de058-00001-of-00002_research.md` |
| 2 | 262144-289257 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp/chunk-076de50de058-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-076de50de058-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp`

Partial view: bytes 0-262144, ending mid-`MemProfContextDisambiguation::applyImport`.

**Purpose:** Implements LLVM MemProf context disambiguation for profile-guided heap optimization. It builds a callsite context graph from MemProf metadata or ThinLTO summaries, clones callsites/functions to separate cold vs not-cold allocation contexts, and annotates or records allocation behavior for later optimization.

**Important symbols/configuration:**
- `CallsiteContextGraph<DerivedCCG, FuncTy, CallTy>`: CRTP graph core shared by regular LTO IR and ThinLTO summary workflows.
- `ContextNode`, `ContextEdge`: graph nodes/edges carrying allocation type bits and context IDs.
- `ModuleCallsiteContextGraph`: IR-backed implementation using `Function` and `Instruction *`.
- `IndexCallsiteContextGraph`: ThinLTO summary-backed implementation using `FunctionSummary` and `IndexCall`.
- `IndexCall`: `PointerUnion<CallsiteInfo *, AllocInfo *>` wrapper for summary graph calls/allocations.
- Main graph phases visible: `addAllocNode`, `addStackNodesForMIB`, `updateStackNodes`, `handleCallsitesWithMultipleTargets`, `markBackedges`, `identifyClones`, `mergeClones`, `assignFunctions`.
- Clone naming uses `.memprof.` via `getMemProfFuncName`, `isMemProfClone`, `getMemProfCloneNum`.
- Key hidden options include graph dumping/export (`memprof-export-to-dot`, `memprof-dump-ccg`, `memprof-dot-*`), verification (`memprof-verify-ccg`, `memprof-verify-nodes`), recursion handling, tail-call search depth, clone merging, important-context fixup, and hot/cold allocator support.
- Statistics track clone counts, allocation classification, merge behavior, tail-call recovery, fixups, mismatches, and ThinLTO backend clone duplication.

**Dependencies:** Uses LLVM ADTs (`DenseMap`, `DenseSet`, `MapVector`, `SmallVector`, set helpers), IR types, metadata APIs, ModuleSummaryIndex summaries, GraphWriter/DOT traits, SHA1 hashing, cloning utilities, call promotion utilities, instrumentation/memprof analysis helpers, optimization remarks, and command-line option infrastructure.

**Integration role:** This file bridges MemProf metadata/summaries into concrete cloning decisions. In regular LTO it mutates IR directly: removes memprof/callsite metadata, clones functions, rewrites calls, and adds `"memprof"` allocation attributes. In ThinLTO it records decisions into summary structures (`AllocInfo::Versions`, `CallsiteInfo::Clones`) and later `applyImport` materializes clones and rewrites imported/backend IR. It also emits optimization remarks and optional DOT graph dumps for analysis.

**Key implementation notes:**
- Context IDs are assigned per MIB context and propagated through graph edges.
- Allocation type is stored as bitwise `AllocationType` combinations; ambiguous cold+not-cold falls back to not-cold unless cold-byte threshold logic later chooses cold.
- `updateStackNodes` maps callsite metadata onto graph stack nodes, handles inlining by synthesizing new context nodes, duplicates context IDs when identical stack paths need separate callsite instances, and optionally fixes important cold contexts.
- Tail-call mismatch recovery searches for unique tail-call chains up to `memprof-tail-call-search-depth` and synthesizes missing graph nodes.
- Recursive contexts are handled through configurable callsite/context recursion flags, backedge marking, and deferred cloning.
- `mergeClones` tries to prevent one callsite from calling multiple clones of the same callee by merging compatible callee clone nodes before function assignment.
- ThinLTO backend clone materialization hashes summary clone behavior via `ComputeHash` to avoid duplicate clone bodies, sometimes replacing duplicates with aliases or declarations.

**Risks / sharp edges:**
- Heavy reliance on graph invariants enforced mostly by `assert`; comments note release-build verification gaps.
- Recursive context handling is complex and explicitly contains TODO/FIXME comments around incomplete clone/backedge behavior and imperfect context-id tracking.
- Tail-call chain discovery must be unique; multiple possible chains disable the match to avoid incorrect cloning.
- Indirect/multi-target calls are only conservatively partitioned or skipped in visible code; TODOs mention better ICP/speculative devirtualization handling.
- Alias handling is delicate in ThinLTO, especially weak aliasees prevailing in different modules.
- Function summary clone arrays must stay aligned across callsites/allocs; duplicate clone hashing includes defensive handling for NDEBUG.
- `applyImport` call rewriting avoids `setCalledFunction` to preserve callee type, indicating possible cross-module type mismatch sensitivity.

**Study notes:**
- Start with `CallsiteContextGraph::process` in the unseen portion to understand the top-level phase order.
- Then trace constructor flow for `ModuleCallsiteContextGraph` and `IndexCallsiteContextGraph`; these build the graph and normalize metadata/summary data.
- For correctness, focus on context ID movement helpers: `connectNewNode`, `moveEdgeToExistingCalleeClone`, `moveCalleeEdgeToNewCaller`, and `removeEdgeFromGraph`.
- For cloning behavior, read `identifyClones`, then `mergeClones`, then `assignFunctions`.
- For ThinLTO, pair this file with `ModuleSummaryAnalysis` data structures (`AllocInfo`, `CallsiteInfo`, `MIBInfo`) and the remaining `applyImport` implementation beyond this chunk.

### Chunk 2: `chunk-076de50de058-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp`

This chunk covers the late ThinLTO/module application path for MemProf context disambiguation, indirect-call promotion support, pass entry points, and cleanup of MemProf metadata/attributes.

**Purpose:** apply cloning decisions from a `ModuleSummaryIndex` to IR, assign `memprof` allocation attributes to cloned callsites, promote indirect calls when cloned contexts require different callees, and strip temporary profiling metadata after use. It also exposes the new pass-manager `run` methods for module and summary-index modes.

**Important symbols/configuration:**
- `MemProfContextDisambiguation::applyImport` visible tail: walks functions/calls, matches summaries, creates clones, updates allocation call attributes, handles direct calls, indirect calls, and synthesized tail-call callsites.
- `recordICPInfo`: records indirect-call promotion work when profile candidates map to cloned callee versions.
- `performICP`: performs `pgo::promoteIndirectCall`, rewrites promoted direct calls to target original or `getMemProfFuncName(..., CloneNo)` clones, and updates `MD_prof`.
- `CallsiteContextGraph::process`: main graph workflow: optional dump/dot export, verify, `identifyClones`, `assignFunctions`, optional size reporting.
- `processModule`: chooses import-application mode when `ImportSummary` exists, otherwise builds `ModuleCallsiteContextGraph` if `SupportsHotColdNew`.
- Constructor validates dot export options and optionally loads `MemProfImportSummary` for testing.
- `MemProfRemoveInfo::run`: removes `memprof` function attributes and `MD_memprof` / `MD_callsite`.
- Relevant flags/options referenced: `SupportsHotColdNew`, `DumpCCG`, `ExportToDot`, `VerifyCCG`, `MemProfReportHintedSizes`, `DotGraphScope`, `AllocIdForDot`, `ContextIdForDot`, `MemProfImportSummary`, `MaxSummaryIndirectEdges`, `MemProfRequireDefinitionForPromotion`, `MemProfICPNoInlineThreshold`.

**Dependencies:** this code is tightly coupled to LLVM IR (`Module`, `Function`, `CallBase`, metadata, attributes), ThinLTO summaries (`ModuleSummaryIndex`, `FunctionSummary`, `CallsiteInfo`, `ValueInfo`, `AliasSummary`), optimization remarks (`OptimizationRemarkEmitter`, `ORE`), PGO indirect-call promotion utilities (`pgo::promoteIndirectCall`, `annotateValueSite`), and cloning state via `ValueToValueMapTy`.

**Integration role:** in ThinLTO backend mode, summaries drive concrete IR mutations: allocation calls get hot/cold `memprof` attributes, direct calls are redirected to cloned functions, indirect calls are promoted and then redirected to cloned callees where needed. In non-import mode, this constructs and processes a callsite-context graph to decide cloning. Afterward, metadata cleanup prevents stale `MD_memprof` / `MD_callsite` from affecting later passes.

**Risks / invariants:**
- Several paths assume IR instruction order matches summary order, guarded by debug-only stack-id checks.
- Imported/local/alias summary cases are skipped or special-cased; incorrect summary lookup would silently avoid cloning in release builds.
- `VMaps[J - 1]->empty()` represents duplicate clone handling through alias/declaration; users must preserve this convention when changing clone creation.
- ICP mutates calls after traversal to avoid invalidating iteration; moving promotion earlier could break traversal.
- `MemProfRemoveInfo` asserts that `MD_memprof` does not exist without `MD_callsite`; malformed IR/profile metadata may trip debug builds.
- Promotion can be skipped when targets are unavailable, illegal to promote, or definitions are required but missing.

**Study notes:** read this chunk as the bridge between profile-summary decisions and actual IR. The central pattern is: match call/allocation metadata to summary nodes, ensure enough function clones exist, then specialize each clone’s allocation attributes and callees. The cleanup pass is equally important because MemProf metadata is temporary control data, not intended to survive once decisions have been applied or disabled.
