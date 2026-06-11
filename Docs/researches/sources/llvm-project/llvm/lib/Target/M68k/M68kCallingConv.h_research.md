# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.h`
- Purpose: supplies custom calling-convention helper logic not expressible purely in TableGen.
- Important symbols: `M68kCCState`, `CC_M68k_Any_AssignToReg`.
- Dependencies: `CCState`, LLVM `Type`, generated register enums.
- Integration role: register assignment callback that chooses A-reg priority for pointer arguments and D-reg priority for others.
- Risks/study notes: pointer detection walks `ArgTypeList` with 64-bit values counting as two slots; the header comment admits pointer handling is incomplete.
