# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-align.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-align.s`
Purpose: confirms `.align 5` maps to COFF section flag `IMAGE_SCN_ALIGN_32BYTES`. Integration is MC-to-COFF section header emission; risk is alignment-to-flag translation drift on AArch64 Windows targets.
