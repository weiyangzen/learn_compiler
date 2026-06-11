# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicm-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicm-valid.s`
Positive encode/decode/alias test for `Xqcicm`. It covers all compare variants, immediate boundary values, the compressed `qc.c.mveqz` alias, and a compression rule where `qc.mveqi x9, x9, 0, x12` and even `qc.mvltui x9, x9, 1, x12` collapse to the same compressed form while a changed destination register blocks compression. Integration role is both encoding correctness and compression-pattern selection. Risk: alias checks are matcher-priority sensitive; study note: the final “should not be compressed” example is important because it defines register-equality as part of the pattern.
