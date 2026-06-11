# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/zero-idioms-gpr.s

Source group: `group-007171-7861102afb67`
Grouped report: `Docs/researches/groups/group-007171-7861102afb67_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/zero-idioms-gpr.s`
This file validates zero-idiom handling for general-purpose registers on Znver3 with four small regions: `xorl/addl`, `xorq/addq`, `subl/addl`, and `subq/addq`. In every case the self-zeroing producer is modeled with latency `0`, throughput `0.17`, and no resource pressure, while the dependent `add` has normal one-cycle latency and consumes `Zn3ALU0-3`; timeline output confirms the consumer is not blocked by a true execution dependency. Register-file statistics are part of the contract here: all mappings land in `Zn3IntegerPRF`, with no FP PRF activity, so the test covers both dependency breaking and register-file selection. Dependencies are again limited to `llvm-mca`, `FileCheck`, and the Znver3 machine model. Integration-wise, this is the scalar counterpart to the AVX zero-idiom suite and protects backend renaming/scheduling semantics for classic x86 xor/sub zeroing forms. Risk/study note: coverage is intentionally minimalistic, so it proves dep-breaking for arithmetic consumers but does not probe other interactions such as flag-sensitive follow-up instructions.
