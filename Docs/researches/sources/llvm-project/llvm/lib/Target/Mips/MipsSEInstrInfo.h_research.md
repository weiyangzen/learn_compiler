# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEInstrInfo.h

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEInstrInfo.h`
- Purpose: declaration of the SE-specific `TargetInstrInfo`.
- Important symbols/config:
  - `MipsSEInstrInfo` owns a `const MipsSERegisterInfo RI`.
  - Public overrides cover stack-slot detection, physical register copy, spills/reloads, pseudo expansion, branch inversion, stack-pointer adjustment.
  - `loadImmediate()` is exposed for reuse by frame-index elimination and stack adjustment code.
  - Private helpers match the implementation’s major pseudo-expansion families.
- Dependencies visible here:
  - Inherits from `MipsInstrInfo`; includes `MipsSERegisterInfo.h`.
- Integration role:
  - Central machine-instruction policy object shared by later codegen phases for SE targets.
  - Couples instruction semantics with SE register info.
- Risks:
  - Tight coupling between this class and `MipsSERegisterInfo` means opcode/register-class additions usually require synchronized changes in both files.
- Study notes:
  - This header is a compact checklist for what the SE backend customizes after DAG lowering: copies, spills, branches, pseudos, and immediates.
