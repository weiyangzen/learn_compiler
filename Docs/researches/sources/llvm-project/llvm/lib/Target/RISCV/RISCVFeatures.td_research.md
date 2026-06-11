# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVFeatures.td

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFeatures.td`
- Purpose: canonical TableGen registry of RISC-V ISA extensions, vendor extensions, predicates, bitmasks, tuning features, and CPU-family selectors.
- Important symbols: base classes `RISCVExtension`, `RISCVExperimentalExtension`, `RISCVExtensionBitmask`, `RISCVTuneFeature`; then hundreds of `FeatureStdExt*`, `FeatureVendor*`, `Has*`, `No*`, and tuning flags like `FeaturePermissiveZalrsc`, `FeatureForcedAtomics`, `TuneShortForwardBranchIALU`.
- Dependencies: TableGen `SubtargetFeature`, `Predicate`, `AssemblerPredicate`, implication lists, and generated `RISCVSubtarget` fields.
- Integration role: this file is the feature model for the backend. It drives `-mattr` names, implication graphs, assembler predicates, subtarget booleans, feature-bit encoding, and many legalization/selection condition checks seen elsewhere in this subset.
- Risks: manual implication/bitmask maintenance is error-prone, especially with experimental naming, shorthand extensions, and predicates that encode nontrivial semantic groupings. Some comments note implications enforced outside TableGen (`RISCVISAInfo`) because they cannot be expressed here.
- Study notes: read the top-level helper classes first. Then separate mental buckets: standard ISA/extensions, vendor extensions, LLVM-specific codegen/tuning features, and CPU-family tags. Many backend conditionals in other files map directly to `Has*` predicates defined here.
