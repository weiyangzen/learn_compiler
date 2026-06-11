# Research: sources/llvm-project/llvm/lib/TargetParser/XtensaTargetParser.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/XtensaTargetParser.cpp`
- Purpose: Xtensa-specific CPU and feature name parsing with alias handling.
- Important symbols/config: `CPUInfo`, `FeatureName`, generated tables from `XtensaTargetParser.def`, `getBaseName`, `getAliasName`, `parseCPUKind`, `getCPUFeatures`, `fillValidCPUList`.
- Dependencies/integration/risks/study notes: depends entirely on `.def` metadata for CPUs/features/aliases; feature output is a flat `+feature` list derived from a `uint64_t` bitmask. Main risk is bitmask/table drift as Xtensa grows past simple 64-bit feature packing or alias coverage changes.
