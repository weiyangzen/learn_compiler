# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vbmi.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vbmi.s`
- Purpose: Sapphire Rapids regression for AVX-512VBMI full-width byte-permute and multishift instructions: `vpermb`, `vpermi2b`, `vpermt2b`, `vpmultishiftqb`.
- Important symbols/configuration: tests register, memory, and where applicable broadcast-memory forms, plus masked and zero-masked variants. Checks include per-instruction port pressure, which is the interesting part here.
- Dependencies/integration: exercises a more specialized scheduler path than the AES/IFMA/GFNI files. `vpermb`/`vpmultishiftqb` are modeled heavily on `SPRPort05`; `vpermi2b`/`vpermt2b` add `SPRPort00` pressure and have 3-4 uops.
- Risks: these instructions have more distinct behaviors than the earlier files, so accidental normalization in the scheduler would be a real regression. Masking materially changes latency, so missing masked rows would matter more here.
- Study notes: this file shows the clearest cost split: simple permutes are 1 uop / throughput `1.00`, while ternary permutes are 3-4 uops / throughput `2.00`. Memory forms consistently add load-port pressure on 2/3/10.
