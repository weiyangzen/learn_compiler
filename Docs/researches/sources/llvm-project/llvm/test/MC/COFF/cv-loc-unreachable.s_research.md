# Research: sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable.s`
Purpose: same core regression as `cv-loc-unreachable-2.s` without extra trailing code, checking inline site annotations through an early `retl` and a no-return call path. Important directives are `.cv_fpo_proc`, `.cv_loc`, `.cv_inline_linetable`, and hand-built `.debug$S/.debug$T`; integration is CodeView inline-site annotation synthesis, with risk around zero-length or unreachable ranges after the extra `.cv_loc`.
