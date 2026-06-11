# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-vpclmulqdq.s

Source group: `group-007169-200710b10ea8`
Grouped report: `Docs/researches/groups/group-007169-200710b10ea8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-vpclmulqdq.s`

- Purpose: regression test for Znver3 modeling of the AVX carry-less multiply instruction `vpclmulqdq`.
- Configuration: same MCA/FileCheck flow as sibling tests, fixed to `x86_64` and `znver3`.
- Important coverage: two forms only, register-source and memory-source `vpclmulqdq $11, ...`, enough to verify both base execution cost and folded-load behavior.
- Dependencies/integration: depends on the VPCLMULQDQ instruction definitions and exact Znver3 resource mapping in `llvm-mca`.
- Integration role: focused crypto/specialized-vector scheduling test; complements the VAES file by covering another common cryptographic primitive.
- Risks: because there are only two instructions, any modeling change is obvious but the test gives limited shape coverage beyond one immediate and one operand width. It also assumes the register and memory forms both remain 4 uOps with only latency/load differences.
- Study notes: register form is modeled as `4` uOps, `4` latency, `2.00` throughput, consuming `Zn3FP0` and `Zn3FP1`; memory form increases latency to `11` and adds the expected load/LSU and `Zn3FP45` pressure. This is a good contrast with VAES: both are crypto ops, but `vpclmulqdq` is much heavier in uOps and throughput.
