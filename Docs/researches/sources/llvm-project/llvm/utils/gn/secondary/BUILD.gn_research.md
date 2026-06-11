# Research: sources/llvm-project/llvm/utils/gn/secondary/BUILD.gn

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/BUILD.gn`
Purpose: Root GN target file for LLVM’s secondary-source build, defining the default aggregate test target, symlink-wrapper top-level groups, and a console pool. Important configuration includes a `gn_version >= 2207` assertion, `group("default")` with OS-conditional deps, many wrapper groups like `group("clang") { deps = [ "...:symlinks" ] }`, and `pool("console")`; integration is with LLVM/Clang/Compiler-RT/BOLT/Lldb GN subgraphs. Study note: much of the file is build-graph policy, especially around symlink emulation across platforms.
