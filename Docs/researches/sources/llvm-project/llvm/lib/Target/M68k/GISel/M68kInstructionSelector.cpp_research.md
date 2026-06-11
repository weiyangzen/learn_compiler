# Research: sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kInstructionSelector.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kInstructionSelector.cpp`
- Purpose: GlobalISel instruction selector wrapper around TableGen-generated matcher.
- Important symbols: `M68kInstructionSelector`, `select`, `selectImpl`, `createM68kInstructionSelector`.
- Dependencies: `M68kGenGlobalISel.inc`, register bank info, target machine, subtarget.
- Integration role: final GlobalISel pattern selection stage from generic MIR to target MIR.
- Risks/study notes: implementation is intentionally thin; any unsupported generic opcode falls through to generated matcher failure. Non-generic instructions are trusted as already legal/selected.
