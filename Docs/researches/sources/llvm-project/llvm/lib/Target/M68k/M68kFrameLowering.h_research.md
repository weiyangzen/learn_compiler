# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.h`
- Purpose: declares the M68k frame-lowering interface and helper methods.
- Important symbols: overrides for prologue/epilogue, frame index resolution, callee-save handling, stack adjustment/CFI helpers.
- Dependencies: `TargetFrameLowering`, M68k forward declarations.
- Integration role: contract used by register info, target machine, and frame-elimination code.
- Study note: helper API shows key backend concerns explicitly: stack realignment, merged SP updates, and custom CFI emission.
