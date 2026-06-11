# Research: sources/mold/third-party/tbb/src/tbbbind/def/win64-tbbbind.def

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/def/win64-tbbbind.def`
Windows 64-bit module-definition file for `tbbbind`; same export list as win32.

- Important symbols/configuration: identical seven exports.
- Dependencies: linker-side ABI control.
- Integration role: keeps the DLL interface stable across Windows architectures.
- Risks: same as win32; divergence across 32/64-bit export files would be costly for dynamic loading.
- Study notes: together with the Linux files, this confirms the intended full exported surface outside macOS.
