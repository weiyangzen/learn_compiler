# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse2.s

Source group: `group-007088-40cc4a2f3ef7`
Grouped report: `Docs/researches/groups/group-007088-40cc4a2f3ef7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-sse2.s`
- Purpose: very large SSE2 scheduler/resource regression covering FP double/scalar ops, integer SIMD, MMX/XMM crossings, cache-control/fence instructions, non-temporal stores, pack/unpack/shuffle/shift families, and conversion instructions.
- Important configuration: same `llvm-mca`/`FileCheck` pattern; `cmppd $0` and `cmpsd $0` are checked as canonical `cmpeqpd`/`cmpeqsd`, and the file includes both x86_64 scalar moves and legacy MMX forms in one table.
- Dependencies and integration role: this is a dense integration test for the X86 scheduling model, stressing `SBFPDivider` with `divpd/divsd/sqrtpd/sqrtsd`, `SBPort23` for memory forms, `SBPort4` for stores/fences, and special classes for `clflush`, `lfence`, `mfence`, `maskmovdqu`, `movdq2q`, and `movq2dq`.
- Risks and study notes: because it mixes many instruction domains, this file is especially brittle to backend refactors, mnemonic canonicalization changes, and domain-crossing model tweaks; good study anchors are the cost jump from SSE1 to SSE2 divide/sqrt, the 0.50 throughput of many packed integer ops, and the extra uOps for variable-count shifts versus immediate-count shifts.
