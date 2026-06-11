# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-bmi1.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-bmi1.s`
- Purpose: verifies Znver1 MCA modeling for BMI1 scalar bit-manipulation instructions across 16/32/64-bit and memory/register forms.
- Important symbols/configuration: covers `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`; `CHECK` lines distinguish fast register forms from load-bearing variants.
- Dependencies/integration role: validates X86 instruction aliases/canonical spellings (`andnl`, `bextrl`, etc.) and the Znver1 resource model for integer ALU execution.
- Risks: these tests encode exact cost assumptions for bitmanip instructions; any backend change in load folding or scheduler classes will invalidate many lines at once.
- Study notes: `andn`/`bextr` are 1-uop, 1-cycle register ops, while `blsi`/`blsmsk`/`blsr`/`tzcnt` are modeled as 2-uop, 2-cycle register ops; memory forms consistently add one AGU-backed load uop and raise latency to 5-6.
