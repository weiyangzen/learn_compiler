# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-clflushopt.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-clflushopt.s`
Single-instruction test for `clflushopt (%rax)` under Sapphire Rapids. It asserts side effects (`U`), both load/store flags, 3 uOps, and a wide multi-port footprint, so its role is validating non-standard memory-system instructions rather than ALU scheduling. Risk: these instructions are microarchitecturally special, so model churn can be noisy and hard to justify from first principles.
