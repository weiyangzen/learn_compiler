# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2-xfail.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2-xfail.s`
Expected-failure placeholder for `rdhwr` on `mips4`, marked `XFAIL: *` and wired to XPASS if assembly ever starts failing. It exists to record a known missing rejection in LLVM MC. The risk is obvious: always-XFAIL tests are easy to forget and can hide when the underlying issue is actually fixed.
