# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-movbe.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-movbe.s`
- Purpose: tests byte-swap move instructions on Znver1 for 16/32/64-bit load and store directions.
- Important symbols/configuration: `movbe{w,l,q}` are all asserted as 1-uop, 5-cycle, 0.50-throughput operations with appropriate load/store flags.
- Dependencies/integration role: confirms MCA handles `movbe` as a memory op with inline endian conversion, not as separate load/store plus explicit `bswap`.
- Risks: the file does not compare against equivalent instruction sequences, so it only locks down the direct opcode model.
- Study notes: both directions have identical costs and distribute pressure across AGUs plus all four ALUs.
