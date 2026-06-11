# Research: sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.cpp`
- Purpose: gathers predicate-backed subtarget features and emits helper code/tables for feature-bit computation and predicate checking.
- Important symbols/configuration: `SubtargetFeatureInfo::getAll` filters `Predicate` defs to assembler-relevant, nontrivial ones; `emitSubtargetFeatureBitEnumeration` emits bit indices including optional HwMode bits; `emitComputeAvailableFeatures` and `emitComputeAssemblerAvailableFeatures` generate runtime feature-bitset builders; `emitPredicateCheck` and `emitMCPredicateCheck` emit inline condition checks from `CondString` or `AssemblerCondDag`.
- Dependencies: `SubtargetFeatureInfo.h`, `Types.h`, `Record`, llvm-config, and diagnostics.
- Integration role: shared feature-metadata layer used by selector/matcher emitters and assembler-related generators to convert declarative predicates into compact bitsets and runtime tests.
- Risks: there are two parallel predicate representations (`CondString` and `AssemblerCondDag`) with different emitters and capabilities. `emitFeaturesAux` only handles specific dag operators (`not`, `any_of`, `all_of`, feature defs); invalid dags fatal out.
- Study notes: the important split is “feature discovery/indexing” vs “code emission from those features.” HwMode bits are injected as synthetic feature bits.
