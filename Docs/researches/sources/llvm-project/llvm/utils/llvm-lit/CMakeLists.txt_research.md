# Research: sources/llvm-project/llvm/utils/llvm-lit/CMakeLists.txt

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-lit/CMakeLists.txt`
- Purpose: generates the `llvm-lit` launcher script and Windows wrapper from configured source/build-tree config mappings.
- Important symbols/config: global property `LLVM_LIT_CONFIG_FILES`, helper `get_llvm_lit_path`, `LLVM_LIT_CONFIG_MAP`, `configure_file`, and `CMAKE_CFG_INTDIR` handling for single- vs multi-config generators.
- Dependencies: LLVM CMake helper macros/functions like `make_paths_relative`; template files `llvm-lit.in` and `llvm-lit.cmd.in`.
- Integration role: bridges CMake build metadata into the Python launcher so lit can remap source configs to generated site configs.
- Risks: interleaved main/site config pair assumption is implicit; malformed global property length or odd pairing would misgenerate `map_config` calls.
- Study notes: multi-config builds emit one launcher per build mode by substituting `CMAKE_CFG_INTDIR` occurrences in output paths.
