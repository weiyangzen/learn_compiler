# Research: sources/llvm-project/llvm/lib/Target/X86/Disassembler/X86Disassembler.cpp

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/Disassembler/X86Disassembler.cpp`
Purpose: the MC-layer x86 disassembler implementation. It drives prefix/opcode/operand decoding using generated tables, then translates the internal decode result into `MCInst`.

Important symbols and flow:
- `ModRMDecision`, `OpcodeDecision`, `ContextDecision` mirror the generated decode tables from `X86GenDisassemblerTables.inc`.
- `readPrefixes`, `readOpcode`, `readModRM`, `readSIB`, `readDisplacement`, `readImmediate`, `readOperands` progressively fill `InternalInstruction`.
- `getInstructionID` builds an attribute mask from mode, legacy prefixes, REX/REX2, VEX/XOP/EVEX state, then resolves the instruction through the generated tables.
- `translateInstruction` and helpers (`translateRegister`, `translateImmediate`, `translateRM*`) map decoded state into LLVM `MCInst` operands.

Dependencies:
- Heavily coupled to `X86DisassemblerDecoder.h`/`...Common.h` macros, enums, and `InternalInstruction`.
- Uses generated tables and operand descriptors from `X86GenDisassemblerTables.inc`.
- Integrates with LLVM MC APIs: `MCDisassembler`, `MCInstrInfo`, `MCOperand`, symbolic operand/comment hooks.

Integration role:
- `X86GenericDisassembler::getInstruction` is the entry point used by `MCDisassembler`.
- `LLVMInitializeX86Disassembler` registers the implementation for both x86-32 and x86-64 targets.

Risks and sharp edges:
- Many manual fixups compensate for table limitations: W-bit ambiguities, 16-bit/opsize equivalence, `REX.b` turning `0x90` into `XCHG`, absolute moves, PAUSE/xacquire/xrelease handling.
- Prefix parsing is subtle and partially marked with TODOs; EVEX/VEX/XOP/REX2 interactions are easy to break.
- Failure is mostly signaled by `-1`/`true` returns, so decode paths depend on careful cursor management and “unconsume” behavior.
- The 15-byte instruction limit is only debug-noted here, not enforced as a hard failure.

Study notes:
- Trace `getInstruction` end to end once; most behavior becomes clear after following `readPrefixes -> readOpcode -> getInstructionID -> readOperands -> translateInstruction`.
- Pay attention to how `fixupReg` reinterprets ModR/M results based on operand type; raw ModR/M register decoding is intentionally generic and corrected later.
- EVEX compressed displacement scaling and writemask/vvvv handling are concentrated in `readOperands`.
