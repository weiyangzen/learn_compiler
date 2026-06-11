# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZFeatures.td

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZFeatures.td`
Purpose: declarative feature matrix for SystemZ subtargets across architecture editions and optional facilities. Important symbols/configuration: `SystemZFeature`/`SystemZMissingFeature` helper classes, per-facility feature defs (`FeatureVector`, `FeatureLoadAndTrap`, etc.), `NoVecHwMode`, and cumulative supported/unsupported feature lists from Arch8 through Arch15. Dependencies/integration: feeds generated subtarget predicates used by instruction selection, asm predicates, scheduler/model selection, and pass feature checks like `hasVector()` or `hasFastSerialization()`. Risks/study notes: feature spelling and cumulative list composition define the backend’s architectural contract; typos or wrong inclusion chains would silently skew processor models.
