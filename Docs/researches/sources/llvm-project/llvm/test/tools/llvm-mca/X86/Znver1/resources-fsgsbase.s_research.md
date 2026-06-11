# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-fsgsbase.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-fsgsbase.s`
- Purpose: validates support for FS/GS base read/write instructions on Znver1.
- Important symbols/configuration: covers `rdfsbase`, `rdgsbase`, `wrfsbase`, `wrgsbase` in 32/64-bit forms; all are marked side-effecting and both load/store-capable in MCA output.
- Dependencies/integration role: checks AMD64 system-instruction decoding and that MCA treats them as special architectural state operations.
- Risks: the model is highly abstracted (`latency 100`, zero resource pressure), so correctness is mostly about classification, not timing realism.
- Study notes: useful for spotting that LLVM treats these as heavyweight privileged-ish state interactions rather than normal integer moves.
