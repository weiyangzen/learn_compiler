# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-fsgsbase.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-fsgsbase.s`
Tests `rdfsbase/rdgsbase/wrfsbase/wrgsbase` in 32-bit and 64-bit forms. All are modeled as side-effecting, load+store-like, 1-uOp instructions with very high latency (`100`) and low throughput (`0.25`), validating privileged/stateful instruction-table entries rather than normal ALU execution. Study note: identical numbers across read/write and width variants indicate the model intentionally abstracts away finer distinctions.
