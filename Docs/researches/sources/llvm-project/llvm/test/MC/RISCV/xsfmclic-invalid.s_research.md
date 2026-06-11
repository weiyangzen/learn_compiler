# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfmclic-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfmclic-invalid.s`
Feature-gating test for SiFive machine CLIC CSR names under `-experimental-xsfmclic`. It verifies that symbolic CSR names like `sf.mtvt`, `sf.mnxti`, and `sf.mscratchcswl` are rejected unless the experimental extension is enabled. Integration role is CSR name table gating. Risk: because only disabled-mode is checked, numeric-encoding correctness lives entirely in the valid file. Study note: this is a naming/feature test, not a custom instruction test.
