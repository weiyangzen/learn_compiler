# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid-alt.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid-alt.s`
Purpose: negative test for invalid alternate element-width spellings in `vsetvli` when experimental alt-width extensions are enabled. Important configuration: runs under `+experimental-zvfbfa` and `+experimental-zvfofp8min`, but still rejects `e32alt` and `e64alt`, allowing only the listed alt forms in the diagnostic. Integration role: pins operand-parser validation and exact diagnostic text for experimental vtype syntax. Study note: this clarifies that alt SEW support is intentionally narrow even when experimental extensions are enabled.
