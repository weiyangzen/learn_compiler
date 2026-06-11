# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip.s`
Purpose: Positive assembly/objdump coverage for experimental zip/pair/unzip operations.
Important symbols/configuration: Uses `+experimental-zvzip` and `-riscv-no-aliases`; tests masked/unmasked `vzip.vv`, `vpaire.vv`, `vpairo.vv`, `vunzipe.v`, `vunzipo.v` on both XLENs.
Dependencies/integration: Focused on exact mnemonic/encoding rendering rather than feature-gate negatives.
Risks/study notes: There appears to be a duplicated `vunzipe.v` check where `vunzipo.v` masked might have been expected; worth flagging as a possible copy/paste oddity in test intent.
