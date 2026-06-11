# Research: sources/llvm-project/llvm/lib/Target/VE/VEAsmPrinter.cpp

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEAsmPrinter.cpp`
Purpose: lowers VE `MachineInstr` to emitted MC instructions / GAS syntax, including expansion of VE pseudos for GOT/PLT/TLS addressing.

Important symbols/configuration:
- `VEAsmPrinter` extends `AsmPrinter`.
- Pseudo lowerers: `lowerGETGOTAndEmitMCInsts`, `lowerGETFunPLTAndEmitMCInsts`, `lowerGETTLSAddrAndEmitMCInsts`.
- Helper emitters synthesize real MC instructions: `emitSIC`, `emitBSIC`, `emitLEAzzi`, `emitLEASLzzi`, `emitLEAzii`, `emitLEASLrri`, `emitANDrm`, `emitHiLo`.
- `emitInstruction` intercepts `DBG_VALUE`, `VE::GETGOT`, `VE::GETFUNPLT`, `VE::GETTLSADDR`, otherwise lowers bundled instructions with `LowerVEMachineInstrToMCInst`.
- Inline asm support: `PrintAsmOperand`, `PrintAsmMemoryOperand`.

Dependencies/integration:
- Depends on `VE.h`, `VEInstrInfo.h`, MC target streamer/printer types, relocation specifiers (`VE::Specifier`), and `TargetOpcode`.
- Bridges SelectionDAG/MIR pseudos to exact relocation-bearing MC expressions.

Risks/study notes:
- PIC/non-PIC sequences are encoded manually; relocation kind mistakes here would break linkage rather than type-checking.
- Several operand kinds are explicitly unsupported (`MBB`, constant pool in some pseudo paths).
- `PrintAsmOperand` and `printOperand` only handle registers/immediates in this file; other operand kinds must be handled elsewhere or avoided.
