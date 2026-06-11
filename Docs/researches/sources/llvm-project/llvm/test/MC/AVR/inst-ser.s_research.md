# Research: sources/llvm-project/llvm/test/MC/AVR/inst-ser.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-ser.s`
Alias test proving `ser Rd` lowers to `ldi Rd, 255`. Useful study note: disassembler canonicalizes to the base mnemonic (`ldi`), so this is intentionally an alias round-trip asymmetry test.
