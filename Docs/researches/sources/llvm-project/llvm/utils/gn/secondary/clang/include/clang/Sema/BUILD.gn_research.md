# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/Sema/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/Sema/BUILD.gn`
Generates Sema-side attribute metadata: instantiation logic, parsed-attr kinds, type dependence, spelling indexes, and parsed-attr implementations. This is tightly coupled with both `Basic` attribute tables and `lib/Sema`. Risk is subtle mismatches between parse- and sema-side generated attribute views.
