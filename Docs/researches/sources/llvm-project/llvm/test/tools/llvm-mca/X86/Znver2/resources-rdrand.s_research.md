# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-rdrand.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-rdrand.s`
- Purpose: validates `rdrand` instruction-table rows for 16/32/64-bit destinations.
- Important symbols/config: all forms are side-effecting and operand-size-specific.
- Dependencies/integration: ensures `llvm-mca` recognizes hardware RNG instructions for Znver2 and emits stable metadata.
- Notable visible behavior: each form is `1` uOp, latency `100`, throughput `0.25`, with no resource pressure listed.
- Risks/study notes: clearly abstract modeling; useful mainly to prevent accidental removal or reclassification of `rdrand`.
