# Research: sources/mold/third-party/tbb/src/tbbbind/def/lin64-tbbbind.def

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/def/lin64-tbbbind.def`
Linux 64-bit version script fragment; functionally the same export surface as the 32-bit file.

- Important symbols/configuration: same seven `__TBB_internal_*` exports.
- Dependencies: linker consumes it for symbol visibility control.
- Integration role: keeps the 64-bit `tbbbind` ABI minimal and aligned with the implementation.
- Risks: any divergence from the implementation or other platform export files would create platform-specific ABI mismatches.
- Study notes: identical content suggests architecture-specific files exist mainly to fit the build-system naming convention.
