# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16RegisterInfo.cpp

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16RegisterInfo.cpp`
- Purpose: MIPS16-specific `TargetRegisterInfo` implementation, mainly frame-index elimination and a minimal scavenging policy.
- Important symbols: `requiresRegisterScavenging`, `requiresFrameIndexScavenging`, and `useFPForScavengingIndex` all return `false`; `saveScavengerRegister()` spills through `Mips::T0` with `copyPhysReg`. `intRegClass()` hardcodes 32-bit integer values to `CPU16RegsRegClass`.
- Core logic: `eliminateFI()` chooses a base register for a frame index. Callee-saved slots use `SP`; other objects use `S0` when the function has an FP, otherwise a fallback register from operand `OpNo+2` if present, else `SP`. It computes final offset as `SPOffset + StackSize + existing_imm`.
- Dependencies/integration: uses `MachineFrameInfo`, `TargetFrameLowering::hasFP`, `Mips16InstrInfo::validImmediate()`, and `Mips16InstrInfo::loadImmediate()` to repair out-of-range offsets by materializing a new base register before patching operands.
- Risks: scavenging is declared unnecessary globally, but `saveScavengerRegister()` still exists and assumes `T0` is available. `eliminateFI()` depends on operand layout (`OpNo+1` immediate, optional `OpNo+2` register) and on callee-saved frame indices being contiguous/sorted in `CSI`. Offset repair sign-extends `NewImm` back to 16 bits, so behavior hinges on `loadImmediate()` choosing a representable remainder.
