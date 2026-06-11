# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdcmlah.s`
Positive regression for `sqrdcmlah` over full-vector and indexed-lane forms, all legal rotations, feature gating, and both direct and indexed disassembly cases. It integrates parser, immediate-field encoding, indexed-lane encoding, and objdump pretty-printing; study note is that it is a strong reference for mixed immediate-plus-indexed SVE2 encodings.
