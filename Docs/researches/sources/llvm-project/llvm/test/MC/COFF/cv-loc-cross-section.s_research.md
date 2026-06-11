# Research: sources/llvm-project/llvm/test/MC/COFF/cv-loc-cross-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-cross-section.s`
Purpose: negative test that `.cv_loc` entries for one function cannot span multiple sections. Important pieces are `.cv_loc` before and after switching from `.text` to `.data`, plus `.cv_linetable`; dependency is `llvm-mc` diagnostics, and the study point is that CodeView function line tracking is section-local, so cross-section function bodies must be rejected.
