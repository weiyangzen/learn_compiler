# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv64.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-option-rv64.s`
rv64 companion to the previous file. The mechanics are the same, but the emitted ISA strings are `rv64...`; this is useful for confirming the option-stack and dedup logic is XLEN-agnostic while the symbol contents still reflect the correct base ISA.
