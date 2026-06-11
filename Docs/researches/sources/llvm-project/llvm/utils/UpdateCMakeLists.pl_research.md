# Research: sources/llvm-project/llvm/utils/UpdateCMakeLists.pl

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/UpdateCMakeLists.pl`
Repository-maintenance Perl script that finds `.c`/`.cpp` files and rewrites matching `CMakeLists.txt` source lists. It scans directories, detects target declarations like `add_*_library(` / `add_llvm_target(` / `add_*_executable(`, emits sorted file names, then MD5-compares old vs new before replacing.

Its role is convenience automation, not build-time logic. The main risk is heuristic rewriting: it only understands a narrow CMake structure and can erase manual formatting/grouping inside target source lists.
