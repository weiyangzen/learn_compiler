# Research: sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable.s`
Purpose: regression test for COFF CodeView inline line table emission with nested inline sites and top-level line tables. Important symbols/directives: `"?baz@@YAXXZ"`, `.cv_file`, `.cv_func_id`, two `.cv_inline_site_id`s, `.cv_inline_linetable`, hand-authored `.debug$T/.debug$S` records, and `FileCheck` assertions over `llvm-readobj`, `llvm-objdump`, and `llvm-pdbutil`; integration is MC-to-CodeView symbol/line encoding, with risk around precise code offsets/line deltas and nested-inline annotation ordering.
