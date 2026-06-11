# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCCState.h

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCCState.h`
- Purpose: declares `MipsCCState`, a `CCState` subclass carrying one extra enum for MIPS-specific special calling-convention handling.
- Important symbols:
  - `enum SpecialCallingConvType { Mips16RetHelperConv, NoSpecialCallingConv }`.
  - `getSpecialCallingConvForCallee(...)`: static classifier hook.
  - Constructor stores `SpecialCallingConv`.
  - `getSpecialCallingConv()`: accessor used by generated CC rules.
- Dependencies:
  - Inherits from LLVM `CCState`.
  - Includes `MipsISelLowering.h` and `CallingConvLower.h`.
- Integration role: state object passed through argument/return assignment so TableGen predicates can branch on MIPS-only convention tweaks.
- Risks:
  - The header itself notes this is a stopgap: “should probably be a fully fledged calling convention.”
  - Non-const accessor is slightly dated API style but functionally harmless here.
- Study notes:
  - The key consumer is `CCIfSpecialCallingConv` in `MipsCallingConv.td`.
