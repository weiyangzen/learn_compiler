# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSERegisterInfo.cpp

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSERegisterInfo.cpp`
- Purpose: SE-specific register/frame-index handling, especially stack-object addressing and large-offset materialization.
- Important symbols/config:
  - `requiresRegisterScavenging()` and `requiresFrameIndexScavenging()` both return `true`.
  - `intRegClass()` maps 4-byte to `GPR32`, 8-byte to `GPR64`.
  - `getLoadStoreOffsetSizeInBits()` encodes per-op immediate width, including scaled 10-bit MSA offsets and inline-asm `ZC` constraint handling.
  - `getLoadStoreOffsetAlign()` gives scale/alignment expectations for MSA memory ops.
  - `eliminateFI()` chooses the base register (`SP`, base ptr, or frame reg), computes final offset, and rewrites the instruction. If the offset does not fit, it inserts `ADDiu` or synthesizes a larger immediate using `MipsSEInstrInfo::loadImmediate()`.
- Dependencies visible here:
  - `MipsMachineFunction`, `MipsSEInstrInfo`, `MipsSubtarget`, `MipsTargetMachine`, frame/codegen core classes.
- Integration role:
  - This is the point where abstract frame indices become concrete base+offset addressing, so it directly determines whether later machine instructions are encodable.
  - It is also where MSA scaled-offset encoding constraints become enforced.
- Risks:
  - Addressing-policy logic is subtle: special cases for callee-saves, EH data regs, ISR CP0 saves, stack realignment, fixed objects, var-sized objects.
  - Offset fitting for MSA loads/stores is stricter than normal 16-bit MIPS addressing; bugs here would show up only for particular vector spill layouts.
  - Inline-asm constraint handling is mixed into offset-size logic, so backend changes to asm constraints can affect FI elimination.
- Study notes:
  - Read `eliminateFI()` carefully; it is the key stack-address materialization path.
  - The two small static helpers explain why SE frame lowering must care about opcode-specific scaled immediates, not just raw 16-bit offsets.
