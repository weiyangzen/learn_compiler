# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti4.s`
Positive MC coverage for `luti4` with `.h` and `.b` destinations, both 2-vector and 4-vector grouped forms. Important configuration is the same five-stage harness as other instruction tests, proving assembler, encoder, disassembler, and feature gating all agree on syntax and bytes. Study note: comparing this with `luti2.s` highlights how only opcode bits and legal lane ranges differ.
