# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32e-xqccmp-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32e-xqccmp-invalid.s`
Negative RV32E test for Qualcomm `xqccmp` compressed push/pop-family instructions, with a disassembly side-check that illegal encodings become `<unknown>`. Purpose is RV32E register-set enforcement against `x16-x31`/ABI aliases; risk is dual dependence on both assembler diagnostics and objdump unknown-instruction behavior.
