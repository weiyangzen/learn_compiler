# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-popcnt.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-popcnt.s`
- Purpose: verifies scalar `popcnt` scheduling across 16/32/64-bit register and memory operands.
- Important configuration/symbols: all register forms are 1 uOp, latency 1, throughput 0.50; memory forms are latency 4 and add `MayLoad`.
- Dependencies/integration: exercises BtVer2 integer execution resources only, mainly balanced `JALU0/JALU1`, with `JLAGU` on memory forms.
- Risks/study notes: good reference for “simple scalar ISA extension” behavior on BtVer2. The consistency across widths suggests width-independent execution cost in this model; backend changes to width handling would show up here.
