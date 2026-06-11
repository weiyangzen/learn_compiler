# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32-user-csr-names.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-user-csr-names.s`
rv32 user-level high-half counter CSR coverage. It includes `cycleh`, `timeh`, `instreth`, and `hpmcounter3h` through `hpmcounter31h`, with alias checks like `rdcycleh`; the file’s role is validating both CSR-number mapping and alias disassembly for RV32-only user counters.
