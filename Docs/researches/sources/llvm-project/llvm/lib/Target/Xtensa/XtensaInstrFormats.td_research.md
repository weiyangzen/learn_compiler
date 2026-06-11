# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrFormats.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrFormats.td`
- Purpose: reusable TableGen instruction encoding format classes for 16-bit and 24-bit Xtensa instructions plus pseudos.
- Important definitions: `XtensaInst`, `XtensaInst24`, `XtensaInst16`, encoding families like `RRR_Inst`, `RRI4_Inst`, `RRI8_Inst`, `RI16_Inst`, `CALL_Inst`, `CALLX_Inst`, `BRI8_Inst`, `BRI12_Inst`, `RRRN_Inst`, `RI7_Inst`, `RI6_Inst`, and `Pseudo`.
- Dependencies: all other Xtensa instruction `.td` files build on these classes.
- Integration role: centralizes bitfield layouts, instruction sizes, and the default density predicate for 16-bit encodings.
- Risks: encoding fields are low-level and hand-mapped; a bad bit slice here corrupts every instruction built on that class. `XtensaInst16` unconditionally adds `HasDensity`, so using it in a non-density instruction would be wrong by construction.
- Study notes: understand these classes before reading instruction definitions; most per-instruction code only sets operand aliases and a few bitfields.
