# Research: sources/llvm-project/llvm/tools/llvm-dwp/CMakeLists.txt

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwp/CMakeLists.txt`
- Purpose: builds the `llvm-dwp` split-DWARF package merger and its generated option parser.
- Important configuration: links `DebugInfoDWARF`, `DWP`, `Object`, `Option`, `Support`; tablegens `Opts.inc`; uses `GENERATE_DRIVER`; optionally installs `dwp` symlink.
- Dependencies/integration: depends on LLVM’s DWP library and opt-table generation.
- Risks/study notes: build is straightforward; most behavior lives in the single `llvm-dwp.cpp` source and the `DWP` library.
