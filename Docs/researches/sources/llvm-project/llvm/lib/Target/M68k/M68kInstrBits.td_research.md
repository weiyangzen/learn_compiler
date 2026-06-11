# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBits.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBits.td`
- Purpose: encodes bit-manipulation instructions `BCHG`, `BCLR`, `BSET`, and `BTST`, with codegen patterns primarily for `BTST`.
- Important symbols/configuration: `MxBITEnc_R` and `MxBITEnc_I` define register/immediate encodings; multiclass `MxBIT` generates register and memory variants. `BTST` gets explicit DAG patterns through `MxBITPatR` and `MxBITPatM`.
- Dependencies: depends on shared operand/address-mode encodings and the target SDNode `MxBtst`. Uses `CCR` side effects, which is why the lowering file can model BTST as a condition-producing node.
- Integration role: this file backs the `LowerToBTST`, `LowerSETCC`, `LowerSELECT`, and `LowerBRCOND` optimizations in `M68kISelLowering.cpp`; those routines try hard to canonicalize masked/shifted tests into `M68kISD::BTST`.
- Risks: only `BTST` has visible selection patterns here; the write-modifying bit ops are encoded but not obviously tied to generic IR nodes in this excerpt. Register bit operations are 32-bit-only, while memory bit operations are 8-bit-only, so legalization must respect those architectural limits.
- Study notes: if you want to understand why many zero/nonzero tests become bit tests, pair this file with `LowerAndToBTST` and `LowerTruncateToBTST` in the lowering implementation.
