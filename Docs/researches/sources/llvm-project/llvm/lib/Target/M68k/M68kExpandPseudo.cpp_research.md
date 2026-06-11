# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kExpandPseudo.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kExpandPseudo.cpp`
- Purpose: expands M68k pseudo instructions into real machine instructions late in the pipeline.
- Important symbols: `ExpandMI`, `ExpandMBB`, support for `MOVI*`, `MOVSX/ZX*`, `MOVM*_P`, `TCRETURN*`, `RET`.
- Dependencies: `M68kInstrInfo` helper expanders, frame lowering for stack adjustments, machine function info for tail-call return deltas.
- Integration role: required bridge from pseudo-rich codegen output to encodable machine instructions before MC lowering.
- Risks: switch is large and manual; missing a pseudo causes hard failure later. Tail-call/return expansion mixes control flow and stack fixups, so ABI/frame bugs surface here.
