# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/bitwise.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/bitwise.s`
- Purpose: RVV fixture for logical, shift, narrowing-shift, and clip-style operations.
- Important symbols/configuration: covers `vand/vor/vxor`, `vnsra/vnsrl`, `vnclipu/vnclip`, `vsll/vsra/vsrl`, and saturated shift variants `vssra/vssrl`, again across large `SEW/LMUL` grids and operand modes `vv/vx/vi/wv/wx/wi`.
- Dependencies and integration: relies on RVV mnemonic legality and on the same `vsetvli x28, x0, ... tu, mu` setup pattern used by the arithmetic fixture, so the two files together form a broad RVV input corpus.
- Risks and study notes: because there are no visible CHECKs, correctness pressure falls on downstream consumers. The file is valuable as a map of operand-form coverage, especially the narrowing families where destination/source widths differ and legal tuples are visibly pruned.
