# Research: sources/llvm-project/llvm/lib/Target/MSP430/CMakeLists.txt

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/CMakeLists.txt`
Top-level MSP430 target build script. It sets `LLVM_TARGET_DEFINITIONS`, generates all standard TableGen outputs, builds `MSP430CodeGen`, and adds MC target-desc, target-info, asm parser, and disassembler subdirectories. This file shows MSP430 has a fuller vertical slice wired up than the visible M68k subset.
