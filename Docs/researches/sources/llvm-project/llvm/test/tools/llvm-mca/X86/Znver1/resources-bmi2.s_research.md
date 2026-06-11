# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-bmi2.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-bmi2.s`
- Purpose: Znver1 regression coverage for BMI2 instructions, mixing cheap scalar ops with very expensive bit-deposit/extract and multiplier-backed `mulx`.
- Important symbols/configuration: tests `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, `shrx`; `CHECK` output exposes distinct multiplier usage for `mulx`.
- Dependencies/integration role: ties LLVM’s X86 decoding/canonicalization to Znver1 scheduling classes, especially BMI2-specific execution resources.
- Risks: `pdep`/`pext` are modeled with latency `100` and no resource attribution, so this file documents a coarse fallback as much as a true microarchitectural model; that can mislead performance readers.
- Study notes: `bzhi`/`rorx`/`sarx`/`shlx`/`shrx` are lightweight ALU ops; `mulx{l,q}` consume `ZnMultiplier` plus ALU1 and have much higher throughput cost; memory forms usually add AGU pressure without changing execution shape much.
