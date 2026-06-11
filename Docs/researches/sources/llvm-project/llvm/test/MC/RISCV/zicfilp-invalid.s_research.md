# Research: sources/llvm-project/llvm/test/MC/RISCV/zicfilp-invalid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zicfilp-invalid.s`
Purpose: negative bound check for `lpad` immediate encoding. The only visible rule is that the immediate must fit `[0, 1048575]`; the comments also record that `lpad` is intentionally accepted by assembler/disassembler even without `Zicfilp`, so this file isolates range checking rather than feature gating.
