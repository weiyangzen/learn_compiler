# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kMCInstLower.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMCInstLower.h`
Declares the `M68kMCInstLower` adapter used by the asm printer path. It stores `MCContext`, `MachineFunction`, `TargetMachine`, `MCAsmInfo`, and `M68kAsmPrinter` references, exposing symbol and operand lowering helpers plus `Lower`. It is thin, but its API boundary is important because all backend-to-MC lowering flows through these methods.
