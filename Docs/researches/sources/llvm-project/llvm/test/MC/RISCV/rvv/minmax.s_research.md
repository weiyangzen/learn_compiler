# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/minmax.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/minmax.s`
Purpose: tests integer min/max families `vmin{,u}` and `vmax{,u}` for vector-vector and vector-scalar forms. Integration role: basic ALU opcode coverage, including masked and unmasked encodings. Study note: like other simple arithmetic files, the last byte toggles between masked and unmasked forms; it is a good baseline for reading RVV encoding diffs.
