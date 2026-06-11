# Research: sources/llvm-project/llvm/test/MC/X86/apx/imulzu-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/imulzu-att.s`
Purpose: validates APX `imulzu{w,l,q}` AT&T parsing and exact EVEX bytes for reg/reg and mem/reg forms, with both short-immediate (`0x6b`) and full-immediate (`0x69`) encodings. Important config is `llvm-mc -triple x86_64 -show-encoding` plus `not ... -triple i386` with `ERROR-COUNT-12`; it integrates as a 64-bit-only assembler regression for extended regs/addressing, but coverage is narrow to positive encodings and diagnostic count.
