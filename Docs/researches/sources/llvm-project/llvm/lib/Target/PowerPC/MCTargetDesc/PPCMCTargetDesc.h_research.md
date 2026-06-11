# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.h

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCTargetDesc.h`
- Purpose: public MC-target-description header for PPC, exposing factory functions, helper utilities, register/instruction enums, and PPC-specific instruction-flag definitions.
- Important symbols: `stripRegisterPrefix`, `getRegNumForOperand`, object-writer/backend/emitter factories; `isRunOfOnes` / `isRunOfOnes64` compute rotate-mask encodability; `PPCII` defines per-instruction TSFlags such as `Prefixed`, `MemriOp`, `SExt32To64`; register-list macros feed disassembler/register-class tables.
- Dependencies: generated `PPCGenRegisterInfo.inc`, `PPCGenInstrInfo.inc`, `PPCGenSubtargetInfo.inc`; LLVM bit-manipulation helpers.
- Integration role: shared low-level contract between MC encoder/decoder, streamer, assembler backend, and generated target tables.
- Risks: heavy macro use can obscure ownership and duplicate definitions (`PPC_REGS0_7` appears twice); TSFlag bit layout must stay consistent with TableGen sources.
- Study notes: helper predicates `isVFRegister`, `isVRRegister`, `isDMRROWpRegister` are small but critical for operand-number remapping and register-class-sensitive encoding.
