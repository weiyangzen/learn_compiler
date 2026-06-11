# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciio-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciio-valid.s`
Positive encode/decode coverage for `qc.outw` and `qc.inw` with representative legal offsets, including the maximum aligned offset for input. Integration role is basic MC correctness for the external I/O extension. Risk: small sample size leaves alias and zero-offset behavior to sibling tests. Study note: both ops use memory-like syntax but are custom I/O instructions, not normal loads/stores.
