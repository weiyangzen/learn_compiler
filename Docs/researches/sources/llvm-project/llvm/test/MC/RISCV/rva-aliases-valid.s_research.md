# Research: sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-valid.s`
Alias-roundtrip test for RV32/RV64 atomic `.w` forms with zero offsets, across all acquire/release suffixes. It documents that `0(a0)` is accepted but printed canonically as `(a0)`, and checks both assembler and objdump behavior with/without aliases.
