# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx1.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx1.s`
- Purpose: large instruction-table coverage file for AVX1-era VEX encodings on generic `x86-64`, spanning floating-point arithmetic, blends, compares, conversions, loads/stores, shuffles, integer SIMD, AES/CLMUL, string compare ops, reciprocal/sqrt/divide, and zeroing instructions.
- Important configuration: uses `-instruction-tables`; every instruction form is explicitly checked for uOps, latency, throughput, load/store/side-effect flags, and then aggregated against generic resources `SBDivider`, `SBFPDivider`, `SBPort0/1/4/5/23`.
- Key symbols/data: visible patterns matter more than individual mnemonics. Register forms are usually single-uOp for simple ALU/logical ops; memory forms generally add a load uOp on `SBPort23`. Expensive/microcoded standouts include `vdiv*`, `vsqrt*`, `vpclmulqdq`, `vpcmpestr*`/`vpcmpistr*`, `vzeroall`, and CSR/state ops like `vldmxcsr`/`vstmxcsr`.
- Dependencies/integration: this is a broad regression surface for the generic AVX scheduling tables and operand classification logic. It also cross-checks instruction aliases/normalized names in `llvm-mca` output, e.g. compare immediates printing as `vcmpeq*` for `$0`.
- Risks/study notes: this is highly brittle by design because it encodes a huge swath of the generic model. It is best read as a taxonomy of instruction classes and their modeled cost patterns: simple vector logic/shuffles, load-augmented forms, divider-pipe users, store-side-effect ops, and microcoded state-management instructions.
