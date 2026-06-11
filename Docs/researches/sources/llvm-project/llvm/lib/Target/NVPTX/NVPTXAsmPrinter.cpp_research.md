# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.cpp`
- Purpose: final NVPTX backend emission layer from `MachineFunction`/`MachineInstr` to PTX text. It prints headers, declarations, globals, function signatures, virtual register declarations, inline asm, debug directives, aliases, and aggregate initializers.
- Important symbols/configuration: `emitInstruction`, `lowerToMCInst`, `lowerOperand`, `encodeVirtualRegister`, `emitFunctionEntryLabel`, `emitGlobals`, `printModuleLevelGV`, `emitFunctionParamList`, `lowerConstantForGV`, `AggBuffer`, `emitKernelFunctionDirectives`, `emitInlineAsm`. `DEPOTNAME` (`__local_depot`) is the synthetic per-function local stack object name.
- Dependencies: tightly coupled to `NVPTXAsmPrinter.h`, `NVPTXDwarfDebug`, `NVPTXSubtarget`, `NVPTXTargetMachine`, `NVPTXInstPrinter`, NVVM property helpers (`getReqNTID`, `getMaxNTID`, `getClusterDim`, etc.), and LLVM `AsmPrinter`/MC/DWARF infrastructure.
- Integration role: consumes machine IR after instruction selection/lowering, enforces PTX syntax restrictions, emits PTX-specific linkage/address-space directives, and bridges LLVM debug info into PTX `.loc`/DWARF behavior.
- Risks: many fatal-error paths encode PTX feature gates and unsupported constructs (`.alias` versioning, managed globals, circular global dependencies, unsupported constant expressions, unsupported initializers, bad register classes/address spaces). Output correctness depends on exact agreement with `NVPTXInstPrinter::printRegName` and PTX ISA feature checks.
- Study notes: global emission is def-use ordered because `ptxas` rejects forward global references; shared globals can be demoted into per-function declarations; aggregate initialization has complex pointer/symbol handling with `generic(...)` and PTX `mask()` forms; inline asm gets per-line `.loc` emission only for PTX-looking instruction lines.
