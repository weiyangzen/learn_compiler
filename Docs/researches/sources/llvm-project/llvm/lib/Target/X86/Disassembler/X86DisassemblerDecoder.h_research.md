# Research: sources/llvm-project/llvm/lib/Target/X86/Disassembler/X86DisassemblerDecoder.h

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/Disassembler/X86DisassemblerDecoder.h`
Purpose: shared decoder-facing definitions for the x86 disassembler. It exposes bitfield extractors, internal register/address enums, and the `InternalInstruction` state object consumed by both decode and translation code.

Important symbols/configuration:
- Bitfield macros for ModR/M, SIB, REX, REX2, VEX, XOP, EVEX fields such as `modFromModRM`, `rFromREX`, `ppFromEVEX3of4`.
- Macro-generated register/address lists: `REGS_*`, `EA_BASES_*`, `ALL_REGS`, `ALL_EA_BASES`, `ALL_SIB_BASES`.
- Core enums: `EABase`, `SIBIndex`, `SIBBase`, `Reg`, `SegmentOverride`, `VEXLeadingOpcodeByte`, `VEXPrefixCode`, `VectorExtensionType`.
- `InternalInstruction` stores byte stream state, prefix state, opcode/decode results, ModR/M/SIB/displacement/immediates, operand metadata, and relocation-relevant offsets.

Dependencies:
- Includes `llvm/ADT/ArrayRef.h` and `llvm/Support/X86DisassemblerDecoderCommon.h`.
- Relies on common definitions like `OpcodeType`, `DisassemblerMode`, and `OperandSpecifier`.

Integration role:
- This header is the shared contract between the raw decoder and `X86Disassembler.cpp`.
- Enum ordering and macro expansions are part of the ABI between generated tables and hand-written decode/translation logic.

Risks:
- The file is macro-heavy; enum order is semantically important.
- `InternalInstruction` assumes disciplined zero-initialization and staged mutation.
- “Borrowed” enum spaces like `SIBIndex`/`EABase` make the representation compact but non-obvious.

Study notes:
- Read this file as the vocabulary for the disassembler, not as executable logic.
- Understanding `InternalInstruction` fields is prerequisite for following any decode path in the `.cpp`.
