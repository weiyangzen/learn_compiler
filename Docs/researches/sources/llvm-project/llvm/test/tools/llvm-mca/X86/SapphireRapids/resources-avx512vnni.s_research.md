# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vnni.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vnni.s`
AVX-512 VNNI llvm-mca regression for Sapphire Rapids: `# RUN` fixes `-mcpu=sapphirerapids`, then checks `vpdpbusd/vpdpbusds/vpdpwssd/vpdpwssds` across register, memory, broadcast, masking, and zero-masking forms. Important data is the expected uOps/latency/throughput table and port use (`SPRPort00` compute, load pressure on ports 02/03/10 for memory); integration role is validating the X86 scheduling model and printer normalization (`{%k1} {z}` formatting). Risk/study note: masked and broadcast forms are expected to be performance-identical to unmasked register equivalents except for load cost, so scheduler changes here will break many lines at once.
