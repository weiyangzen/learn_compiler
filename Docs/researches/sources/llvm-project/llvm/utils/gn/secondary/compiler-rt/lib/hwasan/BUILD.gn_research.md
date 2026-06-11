# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/hwasan/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/hwasan/BUILD.gn`
Builds HWASan runtimes: static/shared, C++ add-on, preinit, and a generated linker version script. Important logic selects `hwasan` vs `hwasan_aliases` by CPU, adds `HWASAN_ALIASING_MODE` on x64, and includes arch-specific setjmp/tag-mismatch assembly. Risk is strong platform/ABI dependence and export-script correctness.
