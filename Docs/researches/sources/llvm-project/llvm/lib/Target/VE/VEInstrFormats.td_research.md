# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrFormats.td

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrFormats.td`
Purpose: TableGen instruction-format definitions and shared per-instruction encoding metadata for VE.

Important symbols/configuration:
- `InstVE` base sets `Namespace`, `Size = 8`, opcode placement, asm string, pattern, decoder namespace, and custom `TSFlags` packing for vector/VL metadata.
- Documents VE bitfield remapping from ISA documentation to encoded bit positions.
- Defines major instruction formats:
  - `RM`, `RRM`, `RRMHM` for memory/address forms
  - `CF` for control flow
  - `RR`, `RRFENCE` for arithmetic/fence
  - `RVM`, `RV` for vector transfer/vector ops
  - `Pseudo` for codegen-only pseudos
- `VE_Vector`, `VE_VLInUse`, `VE_VLIndex`, `VE_VLWithMask` are packed into `TSFlags`.

Dependencies/integration:
- Underlies `VEInstrInfo.td` instruction definitions and any code interpreting `TSFlags` for vector/VL behavior.

Risks/study notes:
- The `TSFlags` layout is explicitly cross-coupled with `VEInstrInfo.h`; changing bit assignments here requires matching consumer updates.
- `Pseudo` inherits from `InstVE`, so backend passes can still carry VE-specific metadata even for non-emitted instructions.
