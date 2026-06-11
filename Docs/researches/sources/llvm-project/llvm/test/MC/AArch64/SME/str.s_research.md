# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/str.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/str.s`
Positive encoding/disassembly test for SME `str` of ZA slices. Important symbols are the `za[wN, imm]` selector, optional `[xBase, #imm, mul vl]` addressing, and the standard MC/objdump/feature-gating RUN matrix; the encoded immediates mirror the selector offset, including base-only aliases like `[x0]`. Study note: this file documents the `mul vl` addressing contract that the diagnostics file enforces.
