# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-alu.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-alu.s`
HVX v60 ALU encoding corpus covering packed arithmetic, averages, absdiff, logical ops, shifts, shuffles, predicate-controlled vector ops, and conversion helpers. Important structure is dense `# CHECK` coverage of register-typed operands like `.b/.h/.w/.ub/.uh/.uw` and Q-predicate forms; it integrates as large-scale HVX instruction encoding coverage. Risk is sheer size and low local explanation; study by opcode families rather than linearly.
