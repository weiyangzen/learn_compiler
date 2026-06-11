# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-user-csr-name.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-user-csr-name.s`
Purpose: Tests user-facing CSR naming for the `jvt` CSR used with `Zcmt`.
Important symbols/configuration: Uses `+zcmt`; verifies `csrrs` can reference CSR `jvt` by symbolic name or by numeric `0x017`, and objdump aliases `csrrs rd, csr, zero` to `csrr rd, jvt`.
Dependencies/integration: Connects CSR name tables, assembler parsing, and alias disassembly.
Risks/study notes: This is about CSR metadata, not table-jump opcodes directly. Good reference for how LLVM exposes extension-specific CSR names.
