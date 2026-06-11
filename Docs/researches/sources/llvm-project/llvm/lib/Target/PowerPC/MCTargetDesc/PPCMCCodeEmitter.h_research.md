# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.h

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.h`
- Purpose: declares the PPC MC code emitter interface and the operand/fixup encoding helpers used by TableGen-generated encoder code.
- Important symbols: constructor caches `MCInstrInfo`, `MCContext`, and `IsLittleEndian`; helper methods mirror the `.cpp` encoders for branches, immediates, displacements, TLS, CR masks, and VSR pair encoding.
- Dependencies: subclasses LLVM `MCCodeEmitter`; uses `MCInst`, `MCOperand`, `MCFixup`, `MCSubtargetInfo`, and the generated `getBinaryCodeForInstr`.
- Integration role: header defines the callable surface used by `createPPCMCCodeEmitter` and by the generated emitter include.
- Risks: class stores `const MCContext &`; callers must ensure context lifetime outlives emitter. Template `getImmEncoding` means fixup-kind-specific behavior is split between declaration and TableGen-generated use sites.
- Study notes: `isPrefixedInstruction` and `isNoTOCCallInstr` are ABI/tooling-relevant hooks reused outside plain encoding.
