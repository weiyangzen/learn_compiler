# Research: sources/llvm-project/llvm/lib/Transforms/IPO/IROutliner.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/IROutliner.cpp`
- Purpose: implements the module-level IR outliner that finds structurally similar instruction regions, extracts them with `CodeExtractor`, and then deduplicates multiple extracted functions into one aggregate outlined helper.
- Important state lives in `OutlinableGroup`: shared argument/type layout, output block/PHI bookkeeping, canonical-number mappings, cost/benefit totals, and special handling like `SwiftErrorArgument`. `OutlinableRegion` methods such as `splitCandidate()`, `reattachCandidate()`, `getBenefit()`, and value/block correspondence are core to region surgery and later remapping.
- Region discovery pipeline is: `pruneIncompatibleRegions()` -> constant/input/output analysis via `findSameConstants()`, `findAddInputsOutputs()` -> optional cost model in `findCostBenefit()` -> actual extraction in `extractSection()` -> merge extracted functions in `deduplicateExtractedSections()`.
- Output handling is a major subsystem: outputs may be plain values or exit-path PHIs, are encoded by canonical numbers/GVNs, may require extra store blocks, and can force a synthesized switch in `createSwitchStatement()` when regions need different output-store schemes.
- Key dependencies: `IRSimilarityIdentifier` for region candidates and canonical numbering, `CodeExtractor` for function extraction, `TargetTransformInfo` for cost estimation, `OptimizationRemarkEmitter` for remarks, `DIBuilder`/debug metadata utilities for outlined debug info rewriting, and `ValueMapper` for constant remapping.
- Configuration knobs: external debug flags `DisableBranches`, `DisableIndirectCalls`, `DisableIntrinsics`; local opts `enable-linkonceodr-ir-outlining` and `ir-outlining-no-cost`.
- Integration role: `IROutlinerPass::run()` wires new PM analyses (`TargetIRAnalysis`, `IRSimilarityAnalysis`) and returns `none()` only when outlining changed the module.
- Risks/study notes: this file is extremely stateful and mutation-heavy. The fragile parts are candidate splitting/reattachment, PHI handling across outlined boundaries, `OutputMappings` maintenance after extraction, and keeping `IRInstructionDataList` synchronized with rewritten IR. Debug-info rewriting is intentionally lossy for correctness.
