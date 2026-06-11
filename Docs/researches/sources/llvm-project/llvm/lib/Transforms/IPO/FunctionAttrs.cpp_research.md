# Research: sources/llvm-project/llvm/lib/Transforms/IPO/FunctionAttrs.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionAttrs.cpp`
- Purpose: the main IPO attribute-inference implementation, deriving memory behavior, capture/access properties, return properties, recursion/throw/free/sync/cold/willreturn traits, plus some ThinLTO summary propagation.
- Important symbols/configuration: many stats and hidden toggles (`enable-poison-arg-attr-prop`, `disable-nounwind-inference`, `disable-nofree-inference`, `disable-thinlto-funcattrs`); major helpers include `checkFunctionMemoryAccess`, `addMemoryAttrs`, `addArgumentAttrs`, `addNoAliasAttrs`, `addNonNullAttrs`, `addNoUndefAttrs`, `AttributeInferer`, `deriveAttrsInPostOrder`, and RPO/LTO inference passes.
- Dependencies/integration: ties together AA (`AAResults`, `MemoryEffects`), call-graph forms (`LazyCallGraph`, legacy `CallGraphSCC`), capture tracking, CFG/backedge analysis, constant-range reasoning, FP-class reasoning, summaries (`ModuleSummaryIndex`, `FunctionSummary`), and pass invalidation management. It serves both new-PM CGSCC/module passes and ThinLTO summary mutation.
- Risks/study notes: this file is inference-heavy and conservative around non-exact definitions, external linkage, operand bundles, metadata, volatile memory, callbacks, and SCC recursion. Several analyses are speculative within SCCs and later “meet” into safe attrs; study the separation between body-local inference, SCC-wide propagation, and top-down/RPO inference paths to understand why some attrs are derived in different passes.
