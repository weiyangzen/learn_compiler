# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/add.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/add.s`
Positive MC coverage for SME2 `add`, driven by `llvm-mc`/`llvm-objdump`/`FileCheck` with `+sme2,+sme-i16i64`; it checks encode, disassemble, round-trip decode, required-feature errors, and `<unknown>` output when `sme2` is disabled. The file exercises many operand families visible in the source: tuple adds on `{z*.b/h/s/d}`, `za.s`/`za.d` matrix forms, `vgx2`/`vgx4`, scalar RHS, tuple RHS, lane-list aliases, and wraparound lists like `{z31, z0}`; risk is mainly the huge repetitive table and a few malformed inline bit comments, which make manual auditing error-prone.
