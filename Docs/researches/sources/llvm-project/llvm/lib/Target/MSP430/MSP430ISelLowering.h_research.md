# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.h

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.h`
Interface for the target-lowering implementation. It exposes the full set of custom lowering hooks, inline-asm constraint handling, “free truncate/zext” queries, and custom inserter entry points, which makes it a good roadmap for which IR operations MSP430 handles specially.
