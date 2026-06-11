# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512ifma.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512ifma.s`
- Purpose: regression test for full-width AVX-512IFMA instructions `vpmadd52huq` and `vpmadd52luq` on Sapphire Rapids.
- Important symbols/configuration: ZMM register, memory, broadcast-memory, masked, and zero-masked forms are enumerated; checks verify the generated instruction table and resource pressure.
- Dependencies/integration: tied directly to the Sapphire Rapids IFMA scheduler model. The checks show compute on `SPRPort00` with memory variants adding load-port pressure on 2/3/10.
- Risks: coverage is narrow but repetitive; because every variant is expected to behave the same here, accidental omission of a form would be hard to notice by eye. No special side-effect/store behavior is exercised.
- Study notes: this file is intentionally simple: all forms stay at `1.00` throughput, 1 uop for register forms and 2 for load forms, with masking/zeroing having no visible throughput or port-cost penalty.
