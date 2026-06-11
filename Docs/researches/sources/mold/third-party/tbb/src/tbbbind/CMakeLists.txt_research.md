# Research: sources/mold/third-party/tbb/src/tbbbind/CMakeLists.txt

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/CMakeLists.txt`
Build script for `tbbbind`, the optional affinity/topology helper library backed by hwloc.

- Important symbols/configuration: `tbbbind_build(TBBBIND_NAME REQUIRED_HWLOC_TARGET)` is the core function; exports `TBB::${TBBBIND_NAME}` alias; defines `__TBBBIND_BUILD`; sets SONAME/version from `TBBBIND_BINARY_VERSION`; conditionally applies a platform `.def` export file via `TBB_DEF_FILE_PREFIX`.
- Dependencies: requires an hwloc CMake target (`PkgConfig::HWLOC`, `HWLOC::hwloc_1_11`, `HWLOC::hwloc_2`, `HWLOC::hwloc_2_5`); also consumes project-wide flags/macros such as `TBB_CXX_STD_FLAG`, `tbb_handle_ipo`, `tbb_install_target`.
- Integration role: can produce multiple ABI variants (`tbbbind`, `tbbbind_2_0`, `tbbbind_2_5`) depending on available hwloc versions, letting core TBB use separate topology backends.
- Risks: export-file handling is linker/platform-sensitive; the comment about avoiding `target_link_libraries` for `/DEF` shows a known Windows quirk; target creation silently skips when required hwloc targets are absent.
- Study notes: the bottom branch explains packaging strategy: either one pkg-config-provided target or several named hwloc-versioned builds.
