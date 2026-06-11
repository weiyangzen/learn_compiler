# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.cpp`
Core stack-frame implementation: decides FP usage, emits prologues/epilogues, builds DWARF CFI, spills/restores callee-saved regs, lowers call-frame pseudos, and creates a fixed FP slot before frame finalization. Dependencies are `MSP430MachineFunctionInfo`, `MSP430InstrInfo`, `MSP430RegisterInfo`, and DWARF CFI builders; the risk profile is high because many paths encode 2-byte stack assumptions and manually synchronize machine instructions with unwind state.
