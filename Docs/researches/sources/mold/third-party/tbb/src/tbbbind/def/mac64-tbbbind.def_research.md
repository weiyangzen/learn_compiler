# Research: sources/mold/third-party/tbb/src/tbbbind/def/mac64-tbbbind.def

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/def/mac64-tbbbind.def`
macOS export list for `tbbbind`.

- Important symbols/configuration: exports only `___TBB_internal_initialize_system_topology`, `___TBB_internal_get_default_concurrency`, and `___TBB_internal_destroy_system_topology`; macOS symbol names are prefixed with an extra underscore.
- Dependencies: used by the linker when `TBB_DEF_FILE_PREFIX` selects the macOS file.
- Integration role: much smaller export set than Linux/Windows, implying affinity-apply/restore and handler allocation are not exposed from this build variant.
- Risks: the reduced symbol set is notable; if shared code expects the fuller Linux/Windows surface, macOS must be using a different integration path.
- Study notes: this asymmetry is worth checking against higher-level TBB loading code; it is the most ABI-significant difference among the `.def` files shown.
