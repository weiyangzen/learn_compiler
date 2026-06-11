# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-size/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-size/BUILD.gn`
Builds `llvm-size` via `driver_executable`, generates option parser defs with `tablegen("Opts")`, and optionally creates `size` symlink/copy aliases behind `llvm_install_binutils_symlinks`. Role is GNU-binutils-compatible CLI packaging. Risk/study: symlink group comments show GN top-level targets depend on alias targets, so stale alias behavior is a build concern.
