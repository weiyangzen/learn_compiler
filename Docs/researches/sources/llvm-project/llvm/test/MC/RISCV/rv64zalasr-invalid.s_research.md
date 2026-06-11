# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zalasr-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalasr-invalid.s`
Negative parser test for `Zalasr` load-acquire/store-release mnemonics. It rejects malformed suffix combinations and enforces zero offsets on memory operands; integration-wise it stabilizes mnemonic recognition rather than instruction semantics.
