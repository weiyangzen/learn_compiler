# Research: sources/mold/third-party/tbb/src/tbbbind/def/lin32-tbbbind.def

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/def/lin32-tbbbind.def`
Linux 32-bit version script fragment controlling exported `tbbbind` symbols.

- Important symbols/configuration: exports only `__TBB_internal_initialize_system_topology`, `__TBB_internal_apply_affinity`, `__TBB_internal_restore_affinity`, `__TBB_internal_allocate_binding_handler`, `__TBB_internal_deallocate_binding_handler`, `__TBB_internal_get_default_concurrency`, and `__TBB_internal_destroy_system_topology`.
- Dependencies: consumed by linker flags configured from `CMakeLists.txt`.
- Integration role: narrows the shared-library ABI to the internal TBB-facing entrypoints implemented in `tbb_bind.cpp`.
- Risks: missing exports would break runtime dynamic binding; extra exports would widen ABI unintentionally.
- Study notes: compare directly with `tbb_bind.cpp` extern `"C"` exports.
