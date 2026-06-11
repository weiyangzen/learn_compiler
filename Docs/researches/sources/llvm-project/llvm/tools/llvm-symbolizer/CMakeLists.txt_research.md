# Research: sources/llvm-project/llvm/tools/llvm-symbolizer/CMakeLists.txt

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-symbolizer/CMakeLists.txt`
- Builds `llvm-symbolizer`, generates option parser tables, links `Demangle/Object/Option/Support/Symbolize`, and conditionally links debuginfod/HTTP support when not built via the unified driver.
- Integration note: also installs `llvm-addr2line` and optionally `addr2line` symlinks, so one binary serves multiple command personalities.
