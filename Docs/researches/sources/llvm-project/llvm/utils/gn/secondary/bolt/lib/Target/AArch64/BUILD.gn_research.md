# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Target/AArch64/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Target/AArch64/BUILD.gn`
Builds `LLVMBOLTTargetAArch64`, the AArch64-specific BOLT target layer. Important details are `AArch64MCPlusBuilder.cpp`, `AArch64MCSymbolizer.cpp`, private-header reach-in via `include_dirs`, and explicit dependency on `AArch64/Utils` for generated headers. Risk is fragile dependence on LLVM internal header layout.
