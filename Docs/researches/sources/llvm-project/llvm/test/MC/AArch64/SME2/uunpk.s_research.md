# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uunpk.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uunpk.s`
Positive MC test for `uunpk`, covering widening unpack from single source registers (`z.b -> {z.h,z.h}`, `z.h -> {z.s,z.s}`, `z.s -> {z.d,z.d}`) and grouped-source forms (`{z?.b-z?.b} -> {z?.h-z?.h}`, etc.). The important symbols are the paired destination lists and the width progression across `.b/.h/.s/.d`. Integration role is to lock canonical brace-list printing and exact opcode changes for single-source versus grouped-source variants. Risk/study note: because the file covers each width family systematically, it is a good reference for the mnemonic’s legal widening ladder even without backend implementation files.
