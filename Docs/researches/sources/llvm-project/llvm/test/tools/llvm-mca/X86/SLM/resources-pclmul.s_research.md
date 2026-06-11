# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-pclmul.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-pclmul.s`
- Purpose: regression for carry-less multiply (`pclmulqdq`) on SLM.
- Important configuration: only register and memory-source forms are covered.
- Important symbols/data: register form is heavy (`8` uOps, latency `10`, throughput `10.00`); memory form adds one uOp and MEC pressure but keeps the same throughput. Execution is pinned to `SLM_FPC_RSV0`.
- Dependencies: `llvm-mca` crypto/multiply modeling for SLM and operand decoding with immediate control byte.
- Integration role: checks one specialized crypto instruction whose cost is very different from ordinary SIMD integer ops, so it is easy to regress if mapped to the wrong itinerary.
- Risks/study notes: because only one immediate is used, this file validates scheduling class behavior, not any immediate-dependent semantic variation.
