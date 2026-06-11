# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSERegisterInfo.h

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSERegisterInfo.h`
- Purpose: declaration of the SE-specific register-info class.
- Important symbols/config:
  - `MipsSERegisterInfo : public MipsRegisterInfo`.
  - Declares scavenging requirements, integer register-class selection, and private `eliminateFI()` override.
- Dependencies visible here:
  - Inherits from `MipsRegisterInfo.h`.
- Integration role:
  - Provides the SE target’s register and frame-index policy used by instruction info, frame lowering, and machine register allocation/fixup passes.
- Risks:
  - Small header, but it fronts a high-impact implementation: any change to `eliminateFI()` semantics affects stack references across the backend.
- Study notes:
  - Treat this file as the API boundary; the real behavior is concentrated in the `.cpp`, especially offset encoding and base-register selection.
