# Research: sources/llvm-project/llvm/test/MC/AVR/inst-ldi.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-ldi.s`
Validates `ldi` for legal high registers and one symbolic immediate `SYMBOL+3`. Integration role is immediate-field packing for `Rd in r16..r31`; study note is that symbolic values disassemble as `0` because relocation, not source spelling, is preserved.
