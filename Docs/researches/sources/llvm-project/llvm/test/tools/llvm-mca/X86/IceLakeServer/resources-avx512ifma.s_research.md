# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512ifma.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512ifma.s`
Purpose: `llvm-mca` scheduler test for AVX-512IFMA ZMM instructions on Ice Lake Server.
Important symbols/configuration: Covers `vpmadd52huq` and `vpmadd52luq` with register, memory, broadcast-memory, masked, and zero-masked forms. Both ops are modeled identically here: `1` uOp register / `2` uOps memory, `5`/`12` cycle latency, `0.50` throughput.
Dependencies/integration: Validates IFMA scheduling/resource tables, parser acceptance of `{1to8}` memory broadcast, and output stability of instruction-table mode.
Risks: Since both high-half and low-half forms have identical expectations, a bug affecting only one mnemonic could be missed if scheduling differences are ever introduced later. This file is otherwise compact and tightly coupled to the backend model.
Study notes: Resource tables show a simple pattern: register forms split pressure between ports 0 and 5; memory forms add balanced load pressure on ports 2 and 3. This makes the file a clean baseline for IFMA modeling.
