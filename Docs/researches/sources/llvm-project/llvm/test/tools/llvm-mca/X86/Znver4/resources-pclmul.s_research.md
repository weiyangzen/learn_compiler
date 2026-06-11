# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-pclmul.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-pclmul.s`
Purpose: tests Znver4 resource modeling for carry-less multiply (`pclmulqdq`) register and memory forms.

Important symbols/configuration: two instructions using immediate selector `$11`; register and `(%rax)` memory-source variants.

Dependencies/integration: targets SIMD/crypto scheduling entries and FP-domain resource mapping, plus memory resources for the load form.

Observed model behavior: both forms are `4` uOps with throughput `1.50`; register latency is `4`, memory latency `11`. Resource pressure lands on `Zn4FP0/1` for compute, with memory form additionally using `Zn4FP45` and AGU/LSU/load resources.

Risks/study notes: compact but high-signal crypto-model test. The fixed immediate means this checks one encoded variant only, not selector-dependent behavior.
