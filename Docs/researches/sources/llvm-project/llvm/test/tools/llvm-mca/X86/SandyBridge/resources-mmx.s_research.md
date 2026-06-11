# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-mmx.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-mmx.s`
- Purpose: scheduler regression for classic MMX instructions, including `emms`, MMX moves, pack/unpack, arithmetic, logic, shifts, compares, and multiply-style ops.
- Important symbols/configuration: Sandy Bridge `llvm-mca` run; `emms` is modeled as especially expensive (`31` uOps, `31` latency, side-effectful), while many MMX ALU ops are cheap and memory forms add one uOp plus `SBPort23` load pressure. Some store-like MMX moves are marked side-effectful or store-producing.
- Dependencies and integration: depends on llvm-mca’s continued MMX support, MMX/XMM/GPR cross-domain instructions (`movd`, `movq`), and FileCheck’s exact textual output. This file helps preserve legacy scheduling entries that might otherwise be neglected beside SSE/AVX coverage.
- Risks: MMX is legacy and less frequently exercised, so stale model data is more likely. `emms` in particular is a high-risk canary because its cost and side-effect marking are easy to forget during backend cleanup. Mixed MMX/GPR/XMM instructions also stress printer normalization.
- Study notes: the resource profile shows many MMX vector ops leaning on `SBPort1` or `SBPort5`, while simple logic ops are cheaper; `emms` is the standout serialization-style cleanup operation in the set.
