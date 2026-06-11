# Research: sources/llvm-project/llvm/tools/llc/CMakeLists.txt

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/llc/CMakeLists.txt`
- Purpose: build definition for the `llc` tool.
- Important configuration: links a broad backend/codegen stack plus `Plugins` and `Remarks`; sources are `llc.cpp` and `NewPMDriver.cpp`; depends on `intrinsics_gen` and `SUPPORT_PLUGINS`; exports executable symbols for plugins.
- Dependencies: virtually the full codegen pipeline and all enabled targets.
- Integration role: ensures `llc` can use both normal codegen and plugin-loaded passes/targets.
- Risks: wide link surface means build size and dependency sensitivity are high; plugin symbol export is required for dynamic pass plugins.
- Study notes: `NewPMDriver.cpp` is split out specifically to isolate new pass manager includes from the rest of `llc`.
