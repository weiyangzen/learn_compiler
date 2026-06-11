# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb.s`
Positive encoding test for `sqrshrnb`, using `--no-print-imm-hex` during objdump to stabilize immediate formatting. It pins legal immediate endpoints for each narrowing width and feature gating; study note is that these “nb/nt” files are good references for immediate-field layout in narrowing instructions.
