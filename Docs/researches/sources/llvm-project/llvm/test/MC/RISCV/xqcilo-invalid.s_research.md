# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilo-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilo-invalid.s`
Negative tests for large-offset loads/stores in `xqcilo`. It rejects non-register destinations/sources, missing operands, out-of-range 26-bit signed offsets, and feature gating for all byte/half/word load/store variants. Integration role is operand and immediate-range diagnostics coverage. Risk: it does not probe alignment constraints because the extension appears byte-addressable even for half/word forms. Study note: all variants share the same large signed offset range, which is the defining property under test.
