# Research: sources/llvm-project/llvm/test/MC/COFF/cv-fpo-setframe.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-fpo-setframe.s`
FPO test variant where `.cv_fpo_setframe` establishes `ebp` as the frame register before more CSR saves. It verifies FrameFunc transitions once the virtual frame switches from return-address search to explicit frame-base math.
