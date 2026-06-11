# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips4.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips4.s`
This checks that MIPS4-era FP control and indexed-memory instructions stay unavailable on `-mcpu=mips3` even with a `mips64` triple. Important visible categories are nonzero `fcc` use and indexed FP loads/stores plus FP/int conditional moves, making it a targeted regression net for “64-bit target does not imply MIPS4 FP feature set”; the main risk is dependence on exact diagnostic text across many repeated opcode families.
