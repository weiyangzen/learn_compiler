# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcmop-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmop-valid.s`
Purpose: Positive coverage for compressed may-be-operations (`Zcmop`) and their aliases.
Important symbols/configuration: Requires `+zcmop`; tests raw `c.mop.N` encodings and alias mappings `c.mop.1 -> c.sspush ra`, `c.mop.5 -> c.sspopchk t0`.
Dependencies/integration: Ensures assembler accepts both generic MOP names and selected architectural aliases, and objdump prints aliases where defined.
Risks/study notes: Alias policy matters here: some encodings stay as `c.mop.N`, others pretty-print to semantic names.
