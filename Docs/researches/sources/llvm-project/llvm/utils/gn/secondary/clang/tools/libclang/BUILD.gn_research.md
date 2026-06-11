# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/tools/libclang/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/tools/libclang/BUILD.gn`
Builds shared `libclang` and generates symbol export data from `libclang.map`. Important pieces are platform-specific export handling (`version-script` on ELF, generated export list on macOS/Windows), shared-library linking, and the deliberately incomplete GN feature set noted in comments. Risk is ABI/export correctness and packaging parity.
