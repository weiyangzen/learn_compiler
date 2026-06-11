# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.cpp`
- Purpose: emits the concrete C++ pieces of a `GIMatchTableExecutor`-derived class: type tables, feature bitsets, complex predicate tables, custom renderer tables, and the serialized match table accessor.
- Important symbols/configuration: `AllowExtendedLLT` is a command-line toggle feeding `LLT::setUseExtended`; `emitSubtargetFeatureBitsetImpl` splits features into module-vs-function recomputation buckets and emits `FeatureBitsets[]`; `emitTypeObjects`, `emitComplexPredicates`, `emitCustomOperandRenderers`, and `emitMatchTable` materialize runtime lookup tables.
- Dependencies: uses `GlobalISelMatchTable.h`, `SubtargetFeatureInfo`, `CodeGenHelpers`, and the target-specific virtual hooks declared in the emitter base header.
- Integration role: called after match-table construction to generate the executor implementation that knows how to interpret the serialized table and resolve emitted IDs into predicate bitsets, LLTs, complex matchers, and custom renderers.
- Risks: feature-bitset deduplication depends on deterministic sorting by feature names and `HwModeIdx`; emitted enum/table order must stay synchronized with IDs embedded in the match table; `setupGeneratedPerFunctionState` assumes target-specific `computeAvailableFunctionFeatures` exists and matches the emitted feature partitioning.
- Study notes: this file is mostly table plumbing. The main logic worth tracing is how required rule features become compact enum IDs plus `PredicateBitset` array entries.
