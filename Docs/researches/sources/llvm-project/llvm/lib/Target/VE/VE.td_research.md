# Research: sources/llvm-project/llvm/lib/Target/VE/VE.td

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VE.td`
Purpose: root TableGen description for the VE target, wiring together registers, calling convention, instruction descriptions, parser/writer, processor model, and subtarget feature exposure.

Important symbols/configuration:
- Feature flag: `FeatureEnableVPU` sets `EnableVPU`.
- Includes core target pieces: `VERegisterInfo.td`, `VECallingConv.td`, `VEInstrInfo.td`.
- `defm : RemapAllTargetPseudoPointerOperands<ve_ptr_rc>;` applies pointer pseudo remapping.
- `VEAsmParser` enables duplicate register names and alternate names.
- Processor model: only `"generic"` with `[FeatureEnableVPU]`.
- `VEAsmWriter` uses `InstPrinter`, `PassSubtarget = 1`.
- `VE : Target` binds instruction set, parsers, writers, and register renaming support.

Dependencies/integration:
- Central TableGen entrypoint; generated code feeds instruction selector, asm parser/printer, register classes, and calling convention tables.

Risks/study notes:
- VPU is enabled on the only declared processor here; code paths may assume vector support more broadly than a future no-VPU processor would allow.
- Parser accepts duplicate register names intentionally, so name-resolution behavior matters for diagnostics and asm compatibility.
