# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfofp8min.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvfofp8min.td`
- Purpose: experimental `Zvfofp8min` TableGen support for OFP8 conversion instructions, especially BF16<->OFP8 and FP32->OFP8 narrowing.
- Important symbols: real instructions `VFNCVTBF16_SAT_F_F_W`, `VFNCVT_F_F_Q`, `VFNCVT_SAT_F_F_Q`; LMUL helper `MxListQ`; widening map `AllWidenableInt8ToFloat32Vectors`; `QVRClass` for quartering/widening register-class selection.
- Dependencies/config: gated by `HasStdExtZvfofp8min`; uses `AltFmtType` to split regular vs alternate-format pseudo namespaces; pseudo builders here are explicitly `NoSched`, so scheduling is deferred to reuse sites/pattern users rather than attached locally.
- Integration role: extends existing BF16 conversion names (`PseudoVFWCVTBF16_F_F`, `PseudoVFNCVTBF16_*`) so the OFP8 extension can reuse intrinsic names while switching predicates/alt-format routing.
- Risks/study notes: naming is easy to confuse because `PseudoVFWCVTBF16_F_F` appears here too, but under a different predicate and with OFP8 semantics; `Q` forms use a custom LMUL remap rather than standard `MxListW`, so verify lane-size assumptions when following FP32 narrowing paths.
