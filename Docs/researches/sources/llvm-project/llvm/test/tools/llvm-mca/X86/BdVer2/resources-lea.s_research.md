# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lea.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lea.s`
- Purpose: combinatorial test of `lea` scheduling on BdVer2 over displacement size, base/index choice, scale, and destination width.
- Important symbols/configuration: enumerates zero, `-16`, and `1024` displacements; base-only, index-only, base+index, and scaled addressing; destinations `%cx/%ecx/%rcx`. `leaw` is always 2 uOps and throughput 1.50; `leal`/`leaq` are 1 uOp and throughput 1.00, with latency increasing to 2 for scaled or more complex forms.
- Dependencies/integration role: protects target-specific address-generation modeling, especially the unusual difference between 16-bit and wider destinations.
- Risks: assembler pretty-printing canonicalizes some source spellings in the checks, so source-text changes may not match check text one-to-one. This file also assumes BdVer2 distinguishes simple vs complex `lea` latency.
- Study notes: all pressure is on `PdEX0`/`PdEX1`; no AGU/load pressure appears because `lea` computes addresses without memory access. Complexity primarily affects latency for 32/64-bit forms, not uOp count.
