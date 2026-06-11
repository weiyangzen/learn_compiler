# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMCInstLower.cpp`
- Purpose: lowers SPIR-V `MachineInstr` operands into `MCInst` operands for final emission.
- Important symbols: `SPIRVMCInstLower::lower`; handles operand kinds `MO_GlobalAddress`, `MO_MachineBasicBlock`, `MO_Register`, `MO_Immediate`, and `MO_FPImmediate`; propagates printer width flags from MI to MCInst.
- Dependencies/integration: relies on `SPIRV::ModuleAnalysisInfo` for global-object registers, MBB registers, register aliases, and ext-inst-set registers; fatal-errors on unknown globals because numbering/collection must have happened earlier.
- Risks/study notes: `MO_FPImmediate` uses `createDFPImm(MO.getFPImm()->getValueAPF().convertToFloat())`, which is a lossy-looking path for non-float widths; `OpExtInst` operand index `2` is hard-coded as the ext-inst-set slot.
