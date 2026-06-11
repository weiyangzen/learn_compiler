# Research: sources/llvm-project/llvm/lib/Target/Mips/Disassembler/MipsDisassembler.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Disassembler/MipsDisassembler.cpp`
- Implements the MC disassembler for MIPS, MIPS64, and microMIPS. `MipsDisassembler` derives from `MCDisassembler`, captures endianness plus `FeatureMicroMips`, and exposes feature queries (`hasMips32r6`, `isFP64`, `isGP64`, `hasCnMips`, etc.) used by decode helpers.
- Key integration points are `LLVMInitializeMipsDisassembler()` and `getInstruction()`. Registration binds big- and little-endian targets to separate constructors; `getInstruction()` performs staged decode-table selection based on ISA mode, instruction width, revision, FP/GPR width, and vendor extensions before falling back to failure.
- Most of the file is hand-written operand/instruction decoding glue used by `MipsGenDisassemblerTables.inc`: register-class decoders, memory operand decoders, branch/jump immediate decoders, microMIPS-specific scaled immediates, and opcode-rewriting helpers for ambiguous encodings (`DecodeDEXT`, `DecodeDINS`, grouped branch decoders, CRC operand fixups).
- Dependencies are entirely MC-layer: `MCDecoder`, `MCContext`, `MCRegisterInfo`, generated decoder tables, plus `MipsMCTargetDesc.h`/`MipsTargetInfo.h` for enums and target handles.
- Risks: this file hardcodes many ISA quirks and opcode reinterpretations, so TableGen-generated changes can silently desynchronize with handwritten helpers. Several `llvm_unreachable()` paths assume generated tables never dispatch illegal encodings. `DecodeFIXMEInstruction()` is an explicit placeholder that compiles the backend while guaranteeing decode failure for an unsupported encoding.
- Study note: `readInstruction32()` is especially important for microMIPS because little-endian byte ordering differs from standard MIPS.
