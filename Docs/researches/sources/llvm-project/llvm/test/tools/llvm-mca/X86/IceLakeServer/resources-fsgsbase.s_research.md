# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-fsgsbase.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-fsgsbase.s`
Purpose: regression for FS/GS base read/write instructions. Important symbols/config: `rdfsbase`, `rdgsbase`, `wrfsbase`, `wrgsbase` in 32/64-bit forms, all marked `HasSideEffects (U)` and both `MayLoad`/`MayStore` with 100-cycle latency and 0.25 throughput. Dependencies/integration: validates that `llvm-mca` treats these as special long-latency system-like instructions rather than normal integer ops. Risks/study notes: the uniform 100-cycle latency is likely a coarse scheduler placeholder; these tests are mainly about preserving classification and not accidentally collapsing them into cheap register moves.
