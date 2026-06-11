# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Headers/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Headers/BUILD.gn`
Generates and copies Clang resource headers into `lib/clang/<major>/include`. Important targets emit ARM/RISC-V/HLSL generated headers, then copy a very large static header set plus nested directories such as `cuda_wrappers`, `openmp_wrappers`, and `llvm_libc_wrappers`. Risk is packaging correctness: compiler runtime behavior depends on these headers landing in the right resource dir.
