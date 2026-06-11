# Research: sources/mold/third-party/tbb/integration/windows/env/vars.bat

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/windows/env/vars.bat`
- Purpose: Windows environment setup script for oneTBB; parses arch/runtime flavor and sets DLL/lib/include discovery paths.
- Important symbols/configuration: `TBB_TARGET_ARCH`, `TBB_TARGET_VS`, `TBB_ARCH_SUFFIX`, `TBB_BIN_DIR`, `TBB_DLL_PATH`; supports `ia32`, `intel64`, `vs2019`, `vs2022`, `all`.
- Dependencies/integration role: chooses among multiple package layouts (`redist`, `bin`, parent `redist`) and updates `PATH`, `LIB`, `INCLUDE`, `CPATH`, `CMAKE_PREFIX_PATH`, `PKG_CONFIG_PATH`.
- Risks/study notes: `vs2019` and `vs2022` both map to `vc14`; layout heuristics are path-sensitive and older-layout compatibility logic is embedded in the batch file.
