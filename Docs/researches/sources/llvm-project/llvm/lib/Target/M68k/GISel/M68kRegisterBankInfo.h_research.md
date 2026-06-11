# Research: sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kRegisterBankInfo.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kRegisterBankInfo.h`
- Purpose: declares generated bank structures and final `M68kRegisterBankInfo`.
- Important symbols: `M68kGenRegisterBankInfo`, override `getInstrMapping`.
- Dependencies: `M68kGenRegisterBank.inc`, `RegisterBankInfo`.
- Integration role: interface consumed by instruction selector, call lowering, and GISel pipeline setup.
- Study note: separation between generated declarations and hand-written policy mirrors other LLVM backends.
