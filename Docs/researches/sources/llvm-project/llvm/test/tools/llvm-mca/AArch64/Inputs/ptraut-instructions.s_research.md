# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/ptraut-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/ptraut-instructions.s`
This file covers pointer authentication and authenticated control-flow/load instructions: PAC/AUT forms, zero/SP variants, branch-and-link authenticated forms, authenticated returns, strip instructions (`xpaci`, `xpacd`, `xpaclri`), and authenticated loads `ldraa/ldrab` with boundary offsets and writeback. The interesting configuration detail is explicit stress on SP/XZR special cases and extreme immediates (`4088`, `-4096`), which are common encoder boundary conditions. It serves as targeted PAuth extension coverage; risk lies in ISA-version sensitivity and the subtle operand legality rules around authenticated loads and special registers.
