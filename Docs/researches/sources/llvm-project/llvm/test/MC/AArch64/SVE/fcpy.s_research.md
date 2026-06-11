# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy.s`
- Positive encoding/disassembly test for `fcpy`, with feature-gate checks for both `+sve` and `+sme`, plus unknown-disassembly coverage when decoding without SVE.
- Important structure: `CHECK-ENCODING`, `CHECK-INST`, `CHECK-ERROR`, and `CHECK-UNKNOWN` prefixes; the file enumerates the immediate lattice extensively, showing that printed disassembly canonicalizes to `fmov ...` even when source uses `fcpy`.
- Also tests `movprfx` adjacency compatibility. Study note: this file is effectively a reference table for the encodable FP-immediate space of predicated vector copies.
