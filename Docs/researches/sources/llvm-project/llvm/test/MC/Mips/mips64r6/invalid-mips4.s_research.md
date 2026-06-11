# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips4.s`
- Purpose/coverage: negative MIPS64r6 test for instructions carried from MIPS IV such as `bc1fl`, `bc1tl`, `ldxc1`/`lwxc1`/`sdxc1`/`swxc1`, `prefx`, plus `bgezal`/`bltzal`, all expected to fail with feature-gating errors.
- Notes: Uses `llvm-mc` plus stderr `FileCheck`; this file sits in the ISA-pruning coverage for r6 assembler behavior. Study point: indexed FP memory ops and branch-likely forms are treated as unavailable features, not syntax errors.
