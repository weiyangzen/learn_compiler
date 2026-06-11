# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv-user-csr-names.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv-user-csr-names.s`
CSR-name mapping test for user vector CSRs `vstart`, `vxsat`, `vxrm`, `vcsr`, `vl`, `vtype`, and `vlenb`, using both symbolic and numeric CSR encodings. It also verifies disassembly prefers simple `csrr` aliases when `+v` is active.
