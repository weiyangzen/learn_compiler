# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsEVAInstrFormats.td

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsEVAInstrFormats.td`
- Purpose: defines TableGen encoding primitives for the EVA ASE, especially EVA load/store and TLB-invalidate instruction formats.
- Important symbols/config: `MipsEVAInst` sets `DecoderNamespace = "Mips"` and `EncodingPredicates = [HasStdEnc]`; opcode constants such as `OPCODE6_LBE`, `OPCODE6_SWE`, `OPCODE6_TLBINV`, `OPCODE6_CACHEE`; `SPECIAL3_EVA_LOAD_STORE_FM` packs a 21-bit address into `base` plus 9-bit `offset`; `TLB_FM` emits COP0/TLB form with fixed `CO=1`.
- Dependencies/integration/risks: depends on shared MIPS TableGen building blocks like `MipsInst`, `OPCODE6`, `OPGROUP_SPECIAL3`, `StdArch`. Study note: EVA memory ops here have a narrow 9-bit offset encoding, so later operand classes/decoders must stay aligned with that ABI-visible bit layout.
