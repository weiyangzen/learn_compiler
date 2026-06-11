# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.cpp

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCCodeEmitter.cpp`
- Purpose: implements `PPCMCCodeEmitter`, turning `MCInst` operands into encoded bits plus `MCFixup` records for linker/assembler resolution.
- Important symbols: `addFixup` centralizes PPC fixup creation and PC-relative marking; branch helpers (`getDirectBrEncoding`, `getCondBrEncoding`, absolute variants) choose relocation kinds; `getImmEncoding<Fixup>` and displacement encoders handle half16/DS/DQ/34-bit forms; `getTLSRegEncoding`/`getTLSCallEncoding` emit TLS sequence hints; `isNoTOCCallInstr` recognizes call opcodes needing NOTOC relocation.
- Dependencies: relies on generated `getBinaryCodeForInstr` from `PPCGenMCCodeEmitter.inc`, fixup enums from `PPCFixupKinds.h`, register remapping via `PPC::getRegNumForOperand`, target triple/subtarget info, and endian helpers.
- Integration role: this is the MC-layer encoding boundary used by asm/object emission; `encodeInstruction` writes 4-byte or 8-byte encodings in target endianness and cooperates with XCOFF prefixed-instruction handling via `isPrefixedInstruction`.
- Risks: many paths are assertion-heavy (`llvm_unreachable`, alignment asserts, specifier asserts), so unexpected operand shapes or new opcodes can fail hard in debug builds; fixup byte offsets vary with endianness, making relocation-field bugs easy to introduce; 8-byte prefixed instructions are emitted as two 32-bit words with fixed high/low ordering.
- Study notes: pay attention to 34-bit PC-relative handling, which explicitly distinguishes plain symbol refs, symbol-plus-constant, and fully known immediates; TLS handling uses `fixup_ppc_nofixup` as a relocation-sequence marker rather than data patching.
