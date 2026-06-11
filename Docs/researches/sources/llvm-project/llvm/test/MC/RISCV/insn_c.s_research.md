# Research: sources/llvm-project/llvm/test/MC/RISCV/insn_c.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn_c.s`
Positive compressed `.insn` coverage on rv32/rv64 with `+f,+c`. It validates format families like `cr/ci/ciw/css/cl/cs/ca/cb/cj` plus raw 16-bit encodings, and confirms object disassembly maps them to canonical `c.*` mnemonics; study this file alongside `insn.s` to see the compressed register and immediate packing rules LLVM exposes.
