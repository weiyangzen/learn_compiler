# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/msan/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/msan/BUILD.gn`
Builds MemorySanitizer static runtimes `clang_rt.msan*` for Linux only. Important config includes `-fPIE`, `-ffreestanding`, `complete_static_lib`, and a separate `msan_cxx` library for new/delete. Risk is explicit platform limitation plus several FIXME notes around linkage, ignorelists, and symbol exports.
