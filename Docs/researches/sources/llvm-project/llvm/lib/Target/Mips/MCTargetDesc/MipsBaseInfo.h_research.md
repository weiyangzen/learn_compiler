# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsBaseInfo.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsBaseInfo.h`
- Provides shared low-level MC definitions for MIPS: operand target flags, instruction format bits, operand type enums, and small register-conversion helpers.
- `namespace MipsII` defines `TOF` relocation/operand flags (`MO_GOT`, `MO_TLSGD`, `MO_HIGHER`, `MO_JALR`, `MO_DLLIMPORT`, etc.) and TSFlags layout (`FrmR`, `FrmI`, `IsCTI`, `HasForbiddenSlot`, `HasFCCRegOperand`).
- Helpers `getMSARegFromFReg()` and `getFloatRegFromFReg()` translate between FPU and MSA register namespaces.
- Integration role: shared semantic constants used by emitter, printer, and backend instruction metadata consumers.
- Risk/study note: TSFlags bit meanings are ABI-critical for generated instruction info; changing them requires synchronized TableGen usage.
