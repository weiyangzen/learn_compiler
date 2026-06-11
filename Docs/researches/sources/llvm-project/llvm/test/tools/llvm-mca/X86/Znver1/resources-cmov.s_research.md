# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-cmov.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-cmov.s`
- Purpose: exhaustive Znver1 coverage for conditional moves across all condition codes and 16/32/64-bit sizes, with register and memory sources.
- Important symbols/configuration: every `cmovcc` variant is listed; checks confirm uniform costs independent of condition code spelling.
- Dependencies/integration role: validates alias normalization plus shared scheduler classes for the `cmov` family on Znver1.
- Risks: broad enumeration but shallow variation; it assumes all conditions map identically, so any intentional per-condition specialization would require mass regeneration.
- Study notes: register forms are uniformly 1 uop, latency 1, throughput 0.25; memory forms become 2 uops, latency 5, throughput 0.50, with even ALU distribution and AGU load cost.
