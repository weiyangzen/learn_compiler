# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbs.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbs.s`
- Purpose: input corpus for `Zbs` single-bit set/clear/invert/extract instructions.
- Important symbols/configuration: includes register and immediate forms for `bclr`, `bext`, `binv`, and `bset`.
- Dependencies: requires `Zbs` extension support in the consumer.
- Integration role: compact fixture covering the core opcode family and immediate/register encoding split.
- Risks: immediates are fixed to `1`, so edge-bit positions are not exercised here.
- Study notes: the file is a clean mnemonic map for `Zbs`; the immediate variants are especially relevant for encoding-table testing.
