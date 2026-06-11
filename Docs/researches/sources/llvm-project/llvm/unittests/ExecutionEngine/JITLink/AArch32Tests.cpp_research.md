# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32Tests.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32Tests.cpp`
- **Purpose:** Validates AArch32 relocation kind translation and bitfield encode/decode helpers.
- **Important symbols/configuration:** `MutableHalfWords`/`MutableWord` patch immediate/reg fields while preserving unrelated bits; tests cover ELF relocation round-tripping, dynamic fixup info availability, branch immediate encoders/decoders, and MOVT/MOVW immediate/register field handling.
- **Dependencies:** ELF constants, `aarch32.h`, endian helpers, and internal JITLink AArch32 helper declarations exposed via `LLVM_ABI`.
- **Integration role:** Serves as low-level ABI correctness coverage for relocation encoding/decoding used by AArch32 JITLink backends.
- **Risks:** Highly implementation-coupled: depends on exact masks, range definitions, and helper symbols remaining reachable. “Bare” thumb-call test appears to reuse J1J2 helpers, so study carefully if behavior changes.
- **Study notes:** Best file here for understanding immediate field packing, preserved bits, and relocation kind mapping.
