# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.h

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.h`
Declaration-only header for the machine-to-MC lowerer and symbol helper methods. Integration role is narrow but critical: asm printing routes through this class before the MC streamer sees instructions.
