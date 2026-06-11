# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpopcntdq.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpopcntdq.s`
Purpose: regression for full-width AVX-512 `vpopcntd`/`vpopcntq`. Important coverage: ZMM register, memory, broadcast, masked, and zero-masked forms; reg forms are 1 uOp, 1-cycle, 1.00 throughput and mem forms 2 uOps, 8-cycle, 1.00 throughput. Dependencies/integration: depends on AVX-512 mask/broadcast parsing and Ice Lake VPOPCNTDQ scheduling tables. Risks/study notes: the checks explicitly claim masking does not alter cost, and that all variants execute as simple Port0 compute plus optional Port2/3 load; if mask handling ever acquires explicit overhead, this file should fail.
