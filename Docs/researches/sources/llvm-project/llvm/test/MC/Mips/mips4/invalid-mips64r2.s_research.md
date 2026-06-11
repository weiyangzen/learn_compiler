# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2.s`
Current negative coverage for `mips4` versus many MIPS64r2-era additions: `di/ei`, `dsbh/dshd`, `mfhc1/mthc1`, `pause`, `seb/seh/wsbh`, and more, alongside selector-specific `mfc0/mtc0` errors. It complements `invalid-mips64.s` with a later feature set. Main risk is overlap and drift between similarly-scoped negative files.
