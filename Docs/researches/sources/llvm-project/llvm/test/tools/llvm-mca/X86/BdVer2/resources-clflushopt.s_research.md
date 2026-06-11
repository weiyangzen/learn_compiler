# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-clflushopt.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-clflushopt.s`
- Purpose: verifies BdVer2 modeling of `clflushopt`.
- Important symbols/configuration: single test case `clflushopt (%rax)`; `CHECK` expects 1 uOp, latency 5, throughput 1.00, both `MayLoad` and `MayStore`, plus `HasSideEffects (U)`.
- Dependencies/integration role: exercises `llvm-mca`’s handling of cache-management instructions that are not normal arithmetic or memory ops.
- Risks: side-effect classification and memory flags are easy places for regressions because this instruction behaves unlike plain loads/stores.
- Study notes: resource pressure is entirely on AGU/load-side resources (`PdAGLU01`, `PdLoad`) with no ALU execution-port pressure.
