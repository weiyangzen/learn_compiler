# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/enable.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/enable.gni`
Declares `clangd_build_xpc = current_os == "mac"`. This single arg controls whether XPC support is compiled throughout clangd GN targets. Study it because many downstream test/build branches hinge on it.
