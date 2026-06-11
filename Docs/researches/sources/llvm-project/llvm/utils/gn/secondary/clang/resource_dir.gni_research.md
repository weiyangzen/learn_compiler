# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/resource_dir.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/resource_dir.gni`
Defines `clang_resource_dir` as `$root_build_dir/lib/clang/$llvm_version_major`. This path is reused by headers and compiler-rt installation targets. Study it because many packaging/copy rules converge here.
