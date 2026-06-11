# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/TypeSanitizer.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/TypeSanitizer.cpp`
- Purpose: TypeSanitizer pass that tracks/validates TBAA-derived memory types via shadow memory or outlined runtime helpers.
- Important symbols/config: outlined mode is default (`ClOutlineInstrumentation`); key runtime ABI includes `__tysan_check`, `__tysan_instrument_mem_inst`, `__tysan_instrument_with_shadow_update`, and `__tysan_set_shadow_type`; type descriptors are synthesized as globals from TBAA metadata.
- Dependencies/integration: consumes `MemoryLocation` TBAA tags, `TargetLibraryInfo`, module metadata `llvm.tysan.globals`, and sanitizer ctor/init helpers; shadow mapping depends on `__tysan_shadow_memory_address` and `__tysan_app_memory_mask`.
- Risks/study notes: if descriptor generation fails the pass gives up early for that function; anonymous type identity is hash-based over member names/offsets; non-outlined mode emits intricate shadow-state CFG with mismatch/unknown/interior-byte checks; only address-space-0 accesses are handled.
