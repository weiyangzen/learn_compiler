# Research: sources/llvm-project/llvm/test/MC/RISCV/machine-csr-names.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/machine-csr-names.s`
Large CSR-name coverage file for machine, debug, trace, state-enable, interrupt, control-transfer, and counter CSRs on rv32/rv64. The repeated pattern checks symbolic CSR names and numeric `uimm12` forms map to the same encoding and disassemble to expected aliases like `csrr`; this is effectively a checksum over LLVM’s CSR name table and alias table.
