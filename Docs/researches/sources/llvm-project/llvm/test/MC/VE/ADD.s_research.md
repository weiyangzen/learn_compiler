# Research: sources/llvm-project/llvm/test/MC/VE/ADD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/ADD.s`
Encoding/round-trip test for VE integer add family: `addu.l`, `addu.w`, `adds.w.sx`, `adds.w.zx`, and `adds.l` across register, immediate, and parenthesized immediate-source forms. Dependencies are VE parser, encoder, and disassembler; role is pinning opcode bytes and signed/zero-extended variant selection. Study note: immediates `63` and `-64` are common VE boundary values used throughout this directory.
