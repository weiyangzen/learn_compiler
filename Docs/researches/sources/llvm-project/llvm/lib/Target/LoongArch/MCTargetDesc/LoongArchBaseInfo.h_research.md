# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.h`
- Purpose: shared MC/backend definitions for LoongArch operand flags, instruction TSFlags, and ABI helpers.
- Important symbols/configuration: `LoongArchII::{MO_*}` relocation/operand flags, `MO_DIRECT_FLAG_MASK`, `MO_RELAX`, AMO/AMCAS TSFlag masks, `LoongArchABI::ABI`.
- Dependencies: `MachineOperand`, MC instruction descriptors, generated target desc enums from `LoongArchMCTargetDesc.h`, `FeatureBitset`.
- Integration role: header contract between assembler/parser/codegen layers for target flags and ABI computation.
- Risks/study notes: comments explicitly require flag values to match TableGen (`LoongArchInstrFormats.td`); direct-flag vs bitmask split is easy to misuse if new flags are added.
