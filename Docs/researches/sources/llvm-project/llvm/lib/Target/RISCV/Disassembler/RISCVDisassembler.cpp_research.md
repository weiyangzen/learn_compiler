# Research: sources/llvm-project/llvm/lib/Target/RISCV/Disassembler/RISCVDisassembler.cpp

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/Disassembler/RISCVDisassembler.cpp`
- Purpose: MC-layer disassembler for RISC-V. It decodes 16/32/48-bit instruction encodings into `MCInst`, selecting decode tables based on active target features and instruction length markers.
- Core structure:
  - `RISCVDisassembler : MCDisassembler` owns `MCInstrInfo` and implements `getInstruction`, plus helpers for 16/32/48-bit decodes.
  - Registration function installs the disassembler for rv32/rv64 and big-endian variants.
- Important symbols/helpers:
  - Register decoders map encoded integers to physical or super-register classes: GPR, filtered GPRs, GPR pairs, compressed pair classes, vector LMUL classes, temp-register classes, and mask registers.
  - Immediate decoders reconstruct semantic immediates used by TableGen operands: zero/nonzero, plus-one, shifted signed values, log2(XLEN), CLUI encoding, FRM, Zcmp reglists.
  - `DecoderListEntry` binds a generated decode table to a feature bitset and human-readable description.
- Decode-table organization:
  - `DecoderList32`, `DecoderList16`, and `DecoderList48` order vendor-extension tables before standard tables.
  - Feature groups aggregate related vendor bits (`XCV`, `XRivos`, `Xqci`, `XSf*`, `XTHead`, `XAndes`, etc.) so a table is considered if any grouped feature is active.
  - Standard table ordering matters; e.g. `DecoderTableZicfiss16` is intentionally checked before generic 16-bit decoding.
- Length-dispatch behavior:
  - `getInstruction` first classifies by low bits: non-`11` => 16-bit.
  - Otherwise it tries 32-bit decode first; only if that fails and the prefix indicates a longer encoding does it derive 48/64/80+ sizes.
  - For unsupported long encodings, it sets `Size` to the encoded width if enough bytes are present, otherwise `0`, and returns `Fail`.
- Dependencies:
  - Uses generated `RISCVGenDisassemblerTables.inc`, MC decode helpers, register info, and `RISCVBaseInfo` feature bits/register classes.
  - Reads 16/32-bit instructions little-endian via `support::endian`; 48-bit is assembled manually bytewise.
- Risks:
  - Decoder correctness depends heavily on table ordering; overlapping vendor/standard encodings must be resolved by sequence, not by strongest match.
  - `DecoderListEntry::haveContainedFeatures` is permissive (`any()` of contained features), which suits grouped vendor tables but means grouped table coverage assumes internal table predicates handle finer distinctions.
  - Big-endian targets are registered, but visible byte reads are little-endian/manual; endianness handling for these targets is not explained in this file.
- Study notes:
  - Useful path: read helper decoders first, then the three decoder lists, then `getInstruction` length dispatch.
  - This file is mostly glue around generated tables; the hand-written logic is in operand decoding and decode-table selection policy.
