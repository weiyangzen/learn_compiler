# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-valid.s`
Positive test for mixed `+zhinx,+zdinx` conversions `fcvt.d.h` and `fcvt.h.d`, including optional rounding on the widening direction. This documents extension composition: `Zhinxmin` functionality here is exercised via visible `+zhinx,+zdinx` enablement rather than an isolated `+zhinxmin` flag.
