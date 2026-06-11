# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisls-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisls-invalid.s`
Negative tests for scaled load/store instructions in `xqcisls`. It validates nonzero index-register requirements for loads, operand count, 3-bit scale/immediate range `[0,7]`, register-vs-immediate operand-kind correctness, and extension gating for both signed/unsigned loads and stores. Integration role is operand matcher coverage for a nonstandard address mode `(base, index, scale)`. Risk: store destination/source zero-register allowances differ by opcode and are only implied by valid cases. Study note: the fourth operand is a small scale/shift selector, not an offset.
