# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-aes.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-aes.s`
- Purpose: instruction-table coverage for Zen 1 AES/AESNI-class instructions.
- Configuration: `-instruction-tables`.
- Covered ops: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, `aeskeygenassist`, with register and memory source variants.
- Important checks:
  - Register forms: `1` uOp, latency `4`, throughput `0.50`.
  - Memory forms: still `1` uOp but latency `11`, `MayLoad=*`; load cost is reflected in latency/resource usage rather than uOp expansion.
  - Resource usage lands on `ZnFPU0` and `ZnFPU1`, with memory forms additionally consuming both AGUs.
- Integration role: validates Zen 1 vector crypto scheduling metadata exposed through `llvm-mca`.
- Risks:
  - Easy to miss if backend changes split memory forms into more uOps; this file asserts the current compact model.
  - AES and VAES-like families should stay consistent; this file is a reference point for that.
- Study notes: this is a compact counterpart to the much larger AVX table file.
