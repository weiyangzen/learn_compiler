# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/SanitizerBinaryMetadata.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/SanitizerBinaryMetadata.cpp`
- Purpose: emits `MD_pcsections`-based binary metadata for sanitizer-aware post-link/binary tools, currently for covered code regions, atomic/shared-memory accesses, and use-after-return relevance.
- Important configuration: pass options are ORed with hidden CLI toggles (`sanitizer-metadata-covered`, `...-atomics`, `...-uar`, weak callbacks, `no_sanitize` behavior). ELF-only and non-GPU are asserted in the constructor.
- Important symbols: `MetadataInfo` (`Covered`, `Atomics`), `SanitizerBinaryMetadata`, `runOn(Function)`, `runOn(Instruction)`, `pretendAtomicAccess`, `maybeSharedMutable`, `useAfterReturnUnsafe`, and section helpers `getSectionName` / `getSectionStart` / `getSectionEnd`.
- Dependencies/integration: attaches `MD_pcsections` to functions/instructions, emits ctor/dtor pairs that call weak `__sanitizer_metadata_*_{add,del}` callbacks with versioned section ranges, and uses `SpecialCaseList` ignorelists plus target-triple section naming. Runtime/consumer ABI is encoded via section names and version bits.
- Behavior details: covered metadata may be emitted implicitly when needed to disambiguate other metadata; atomics metadata marks instructions and sets function feature bits; UAR eligibility is inferred from escaping allocas/tail calls and suppressed for varargs or `no_sanitize_thread`.
- Risks/study notes: strong ABI coupling through section format/versioning; only ELF path is implemented; shared-memory and UAR analyses are intentionally conservative. This file is mainly about stable metadata encoding and selective annotation rather than IR transformation.
