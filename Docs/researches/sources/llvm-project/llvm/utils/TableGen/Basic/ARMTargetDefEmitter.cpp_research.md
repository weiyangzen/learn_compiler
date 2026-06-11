# Research: sources/llvm-project/llvm/utils/TableGen/Basic/ARMTargetDefEmitter.cpp

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/ARMTargetDefEmitter.cpp`
- Purpose: `gen-arm-target-def` backend emitting shared ARM/AArch64 architecture, extension, FMV, CPU, and alias metadata for parsers/backends.
- Important symbols: `collectImpliedFeatures`, `checkFeatureTree`, `emitARMTargetDef`; generated blocks are gated by macros such as `EMIT_ARCHEXTKIND_ENUM`, `EMIT_EXTENSIONS`, `EMIT_FMV_INFO`, `EMIT_EXTENSION_DEPENDENCIES`, `EMIT_ARCHITECTURES`, `EMIT_CPU_ALIAS`, `EMIT_CPU_INFO`.
- Dependencies/integration/risk/study notes: consumes `SubtargetFeature`, `Extension`, `Architecture64`, `ProcessorModel`, `ProcessorAlias`, `FMVExtension`; validates default-extension closure and alias consistency, sorts extensions alphabetically, and emits `ArchInfo`/`ExtensionBitset` initializers; risk areas are recursive implied-feature traversal, special-case hacks (`AEK_RCPC` -> `AEK_RCPC3`, `"generic"`, `"apple-latest"`), and hard failures if profiles or architecture feature lists are malformed.
