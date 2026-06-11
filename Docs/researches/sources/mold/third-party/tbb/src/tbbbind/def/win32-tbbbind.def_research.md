# Research: sources/mold/third-party/tbb/src/tbbbind/def/win32-tbbbind.def

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/def/win32-tbbbind.def`
Windows 32-bit module-definition file for `tbbbind`.

- Important symbols/configuration: exports the same seven `__TBB_internal_*` functions as the Linux files under an `EXPORTS` block.
- Dependencies: injected into linker flags by CMake.
- Integration role: defines the DLL ABI surface explicitly, bypassing compiler export decoration.
- Risks: Windows export naming is sensitive to calling convention and mangling; using a `.def` file avoids some of that, but the names must match the `extern "C"` exports exactly.
- Study notes: aligns cleanly with `tbb_bind.cpp`; compare with the CMake comment about `/DEF` handling.
