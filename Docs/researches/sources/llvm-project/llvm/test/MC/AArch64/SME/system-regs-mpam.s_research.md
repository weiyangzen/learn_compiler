# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-mpam.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-mpam.s`
Positive/negative mixed test for `MPAMSM_EL1`, which requires both `+sme` and `+mpam`. It checks readable and writable encodings, verifies failure if either feature is absent, and confirms objdump prints raw `S3_...` names as `<unknown>` when the required feature set is missing at disassembly time. Study note: this is a good example of cross-extension system register gating beyond plain SME.
