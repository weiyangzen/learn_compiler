# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti.s`
Positive test for Branch Target Identification mnemonics and their hint-space aliasing. With `+bti` or `+v8.5a`, `bti`, `bti c`, `bti j`, and `bti jc` disassemble/print as BTI; with `-bti` the same opcodes print as `hint #32/#34/#36/#38`. Integration role is both assembler and pretty-printer alias control.
