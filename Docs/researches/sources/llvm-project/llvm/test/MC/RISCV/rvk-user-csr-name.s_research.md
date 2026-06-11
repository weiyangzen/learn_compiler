# Research: sources/llvm-project/llvm/test/MC/RISCV/rvk-user-csr-name.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvk-user-csr-name.s`
CSR-name mapping test for the crypto entropy-source CSR `seed` (`0x015`). It checks name/uimm12 assembly and aliasing to plain `csrr` in disassembly when `+zkr` is enabled.
