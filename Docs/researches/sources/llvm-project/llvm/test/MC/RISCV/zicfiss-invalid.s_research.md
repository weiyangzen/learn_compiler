# Research: sources/llvm-project/llvm/test/MC/RISCV/zicfiss-invalid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zicfiss-invalid.s`
Purpose: negative operand validation for shadow-stack instructions. It enforces special register restrictions: `sspopchk` only `ra/t0`, `c.sspush` only `ra`, `c.sspopchk` only `t0`, `sspush` only `ra/t0`, and `ssrdp` cannot target `x0`; dependencies are `+experimental-zicfiss,+zcmop,+c`; integration role is operand-class validation, with risk tied to exact error wording.
