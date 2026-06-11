# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXAndes.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXAndes.td`
- Purpose: describes Andes vendor extensions spanning scalar perf instructions, BF16 scalar/vector conversions, vector special loads, FP packed ops, and vector dot products.
- Important symbols/config: custom SDNodes (`riscv_nds_fmv_bf16_x`, `riscv_nds_fmv_x_anyextbf16`), custom immediates (`bare_simm11_lsb0`, `simm18*`, `simm19_lsb00`, `simm20_lsb000`), `PowerOf2`/`Log2` transforms, and `RISCVNDSVLNTable` for VLN pseudo lookup.
- Dependencies: uses many generic RISC-V/vector TableGen helpers (`RVInst*`, `RISCVVPseudo`, `VPat*`, `Sched*`, `MxList*`, `AllWidenableBF16ToFloatVectors`, `AllFP16Vectors`) plus feature predicates like `HasVendorXAndesPerf`, `HasVendorXAndesBFHCvt`, `HasVendorXAndesVDot`.
- Integration role: mixes concrete encodings with pseudo families and selector patterns, lowering IR/ISD nodes and intrinsics into Andes instructions; the pseudo table for `VLN` is a bridge from `(masked,unsigned,sew,lmul)` to the right pseudo record.
- Risks/study notes: many encodings manually scatter immediate bits, so decode/encode mismatches are a real maintenance risk; several features are RV64-only or FRM/VL/VTYPE-sensitive; `NDS_FMV_*` are codegen-only helper moves, not public ISA surface.
