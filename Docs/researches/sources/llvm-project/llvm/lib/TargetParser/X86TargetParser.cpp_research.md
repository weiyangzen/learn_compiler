# Research: sources/llvm-project/llvm/lib/TargetParser/X86TargetParser.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/X86TargetParser.cpp`
- Purpose: table-driven X86 CPU/feature parser used for CPU selection, tune CPU validation, feature implication updates, multiversion mangling, and `__builtin_cpu_supports` ABI masks.
- Important symbols/config: `ProcInfo`, `FeatureInfo`, massive `Processors[]` table, feature bitset constants for microarchitectures, `FeatureInfos[]` from `.def`, `parseArchX86`, `fillValidCPUArchList`, `getFeaturesForCPU`, `updateImpliedFeatures`, `getCPUDispatchMangling`, `getCpuSupportsMask`, `getFeaturePriority`.
- Dependencies/integration/risks/study notes: depends on `X86TargetParser.def` for feature/ABI metadata and on fixed `CPU_FEATURE_MAX` indexing. The implementation is heavily table-driven but still contains linear scans and handwritten implication chains; risks are stale aliases, missing feature implications, duplicated/disconnected CPU names for dispatch vs `-march`, and ABI mask/mangling mismatches.
