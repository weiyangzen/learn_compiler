# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFormats.td

Source group: `group-006536-1aeb971ac8bd`
Grouped report: `Docs/researches/groups/group-006536-1aeb971ac8bd_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrFormats.td`
Purpose: Encodes the reusable binary layout classes for standard MIPS instructions and establishes per-instruction format tags used by the emitter/decoder path.

Important symbols/configuration:
- Format tags: `Pseudo`, `FrmR`, `FrmI`, `FrmJ`, `FrmFR`, `FrmFI`, `FrmOther`.
- Mapping helpers for standard-to-microMIPS relationships: `MMRel`, `StdMMR6Rel`, `Std2MicroMips`, `Std2MicroMipsR6`.
- Base instruction classes: `MipsInst`, `InstSE`, `MipsPseudo`, `PseudoSE`, `MipsAsmPseudoInst`.
- Encoding classes model raw bitfields for major instruction families: integer (`ADD_FM`, `ADDI_FM`, `BEQ_FM`, `EXT_FM`, `CACHEOP_FM`), system/COP (`MFC3OP_FM`, `COP0_TLB_FM`, `HYPCALL_FM`), and FP (`ADDS_FM`, `ABSS_FM`, `MFC1_FM`, `MADDS_FM`, `BC1F_FM`, `CEQS_FM`, `CMov_*`).

Dependencies/integration:
- `MipsInst` inherits `Instruction` and `PredicateControl`; later `.td` files attach semantic patterns and ISA predicates to these encodings.
- `TSFlags` packing here must stay synchronized with `MCTargetDesc/MipsBaseInfo.h`; flags exposed are `FormBits`, `isCTI`, `hasForbiddenSlot`, `hasFCCRegOperand`.
- All higher-level instruction definition files, including `MipsInstrFPU.td` and `MipsInstrInfo.td`, instantiate these format classes.

Risks:
- Bitfield classes are low-level and repetitive; a wrong field position silently produces mis-encodings.
- The `InstrMapping` tables rely on `BaseOpcode`/`Arch` conventions being set consistently in instruction definitions.
- `TSFlags` synchronization is a hard ABI-like contract between TableGen output and C++ consumers.

Study notes:
- `MipsInst` is the real hub: it fixes size, namespace, opcode top bits, operand lists, asm string, pattern list, and target-specific flags.
- Distinguish semantic superclass (`InstSE`) from encoding classes (`*_FM`); later files combine both in each `def`.
- The FP encoding classes near the end are directly reused by most definitions in `MipsInstrFPU.td`.
