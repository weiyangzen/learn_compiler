# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/framework/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/xpc/framework/BUILD.gn`
Builds the macOS `clangd.xpc` bundle and `ClangdXPC.framework`, including plist generation, copied executables, bundle-data staging, and framework symlinks. Important symbols are `create_bundle`, `write_cmake_config` for plists, and symlink targets matching framework layout. Risk is high because packaging correctness, not compilation, determines runtime success.
