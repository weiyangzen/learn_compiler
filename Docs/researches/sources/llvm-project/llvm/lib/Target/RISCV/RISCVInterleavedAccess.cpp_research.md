# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInterleavedAccess.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInterleavedAccess.cpp`
- Purpose: target lowering support for interleaved/deinterleaved vector memory accesses, converting IR patterns into RISC-V segmented load/store intrinsics.
- Important symbols: legality check `isLegalInterleavedAccessType`; intrinsic ID tables for fixed/scalable `vlseg/vlsseg/vsseg/vssseg`; helper `getMemOperands`; lowering entry points `lowerInterleavedLoad`, `lowerInterleavedStore`, `lowerDeinterleaveIntrinsicToLoad`, `lowerInterleaveIntrinsicToStore`.
- Dependencies/config: depends on RVV legality (`isTypeLegal`, `isLegalElementTypeForRVV`, LMUL decoding), VP/masked intrinsics, tuple intrinsics for scalable vectors, and strict factor limit handling through fixed intrinsic arrays indexed by `Factor - 2`.
- Integration role: this is the IR-to-intrinsic transform used by the generic interleaved access pass to map legal RISC-V vector cases onto segmented memory instructions.
- Risks/study notes: support is limited to factors `<= 8`, “gap mask” cases where skipped fields are trailing, and EVL multiples of factor for VP ops; fixed and scalable paths diverge substantially, with scalable paths materializing `riscv.vector.tuple` values and explicit policy/SEW operands.
