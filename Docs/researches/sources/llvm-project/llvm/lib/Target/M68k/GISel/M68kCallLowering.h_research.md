# Research: sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.h`
- Purpose: declares M68k GlobalISel call-lowering classes and incoming-value helper.
- Important symbols: `M68kCallLowering`, `M68kIncomingValueHandler`, overrides for `lowerReturn`, `lowerFormalArguments`, `lowerCall`, `enableBigEndian`.
- Dependencies: generic `CallLowering`, `CallingConvLower`.
- Integration role: public interface between target machine/subtarget setup and GlobalISel pipeline.
- Risks: `StackUsed` in `M68kIncomingValueHandler` is not initialized here, so correctness depends on base-class construction/use patterns elsewhere.
