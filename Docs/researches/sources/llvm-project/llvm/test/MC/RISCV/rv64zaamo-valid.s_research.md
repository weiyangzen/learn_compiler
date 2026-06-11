# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-valid.s`
Comprehensive valid coverage for RV64 doubleword AMOs under both `+a` and `+zaamo`, across all ordering suffixes and mnemonics `amoswap/amoadd/amoxor/amoand/amoor/amomin/amomax/amominu/amomaxu`. It also asserts RV32 rejection, so it is a key gating test for `RV64I` plus atomic subset naming.
