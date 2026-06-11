# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-rdrand.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-rdrand.s`
Purpose: scheduler regression for hardware random generation. Important coverage: `rdrand` in 16/32/64-bit destination forms, all marked side-effecting with 100-cycle latency and 0.25 throughput. Dependencies/integration: validates special-instruction modeling and mnemonic suffix normalization. Risks/study notes: like the FS/GS-base file, the uniform long latency is a coarse model snapshot; the test mainly ensures these stay expensive and side-effectful.
