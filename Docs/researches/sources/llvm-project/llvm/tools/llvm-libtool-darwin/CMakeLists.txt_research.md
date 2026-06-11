# Research: sources/llvm-project/llvm/tools/llvm-libtool-darwin/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-libtool-darwin/CMakeLists.txt`
Purpose: build configuration for Darwin `libtool` compatibility utility. It sets link components, tablegens option parser code from `Opts.td`, builds `llvm-libtool-darwin.cpp`, and optionally installs a `libtool` symlink. Integration role: standard LLVM driver-style tool setup with generated option parsing; study note is the `GENERATE_DRIVER` dependency, which implies use of LLVM’s driver infrastructure.
