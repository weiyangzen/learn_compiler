# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXCV.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXCV.td`
- Purpose: implements CORE-V vendor extensions for bit manipulation, MAC/multiply, ALU ops, SIMD subword ops, immediate branches, custom memory forms, and event load (`cv.elw`).
- Important symbols/config: `CVrr` is the key reg+reg address operand/complex pattern; immediate helpers include `cv_tuimm2`, `cv_tuimm5`, `cv_uimm10`, `CV_LO5`, `CV_HI5`, `powerOf2Minus1`, `trailing1sPlus1`; major templates are `CVBitManip*`, `CVInstMac*`, `CVInstAlu*`, `CVSIMD*`, and custom load/store classes.
- Dependencies: almost everything is gated by `IsRV32` plus feature predicates (`HasVendorXCVbitmanip`, `HasVendorXCVmac`, `HasVendorXCValu`, `HasVendorXCVsimd`, `HasVendorXCVmem`, `HasVendorXCVelw`); selection depends on intrinsic names like `int_riscv_cv_*`.
- Integration role: provides both assembly-visible instructions and codegen patterns for IR idioms, intrinsics, and memory addressing; post-increment memory forms tie writeback registers to the base via constraints.
- Risks/study notes: scheduling is mostly `Sched<[]>`, so latency/throughput modeling is minimal here; many patterns depend on exact selector canonicalization; the bitmanip immediate forms split 10-bit logical immediates into hi/lo 5-bit fields via transforms.
