# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/refactor/tweaks/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/refactor/tweaks/BUILD.gn`
Builds the `tweaks` source set for clangd mini-refactorings. Using `source_set` instead of `static_library` is the key design choice so global constructors registering tweaks are not dead-stripped. Study it as plugin-style registration embodied in normal build rules.
