# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/BUILD.gn`
Builds two libraries: `clangdXpcJsonConversions` and `clangdXpcTransport`. The split isolates JSON/XPC value conversion from transport mechanics and feature-driven clangd integration. Risk is macOS-only code paths getting less routine exercise.
