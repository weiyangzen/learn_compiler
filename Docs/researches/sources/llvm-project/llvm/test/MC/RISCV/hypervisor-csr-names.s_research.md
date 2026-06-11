# Research: sources/llvm-project/llvm/test/MC/RISCV/hypervisor-csr-names.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/hypervisor-csr-names.s`
- Purpose: broad CSR name/encoding/disassembly coverage for hypervisor-related CSRs on `riscv32` and `riscv64`.
- Important symbols/config: for each CSR, the file tests both mnemonic name and numeric `uimm12`, checking `csrrs ... , zero` encodings and canonical disassembly aliases (`csrr`). Covered groups include hypervisor trap setup/handling, configuration, translation, debug/trace, virtual supervisor state, Smstateen, advanced interrupt architecture, and control transfer records.
- Dependencies/integration: depends on the assembler’s CSR lookup tables and disassembler name tables for a large set of non-base CSRs such as `hstatus`, `hgatp`, `vsstatus`, `vstimecmp`, `vsctrctl`, and many more.
- Risks/study notes: this is table-validation rather than behavior validation. Because it is repetitive and name-heavy, the main regression risk is wrong CSR number/name pairing or accidental omission when new CSRs are added.
