# Research: sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-att.s`
- Purpose: 32-bit AT&T syntax tests for AVX NE-convert/broadcast instructions, including BF16 and FP16-related families.
- Important configuration: `-triple i686-unknown-unknown`; covers `vbcstnebf162ps`, `vbcstnesh2ps`, `vcvtnee*`, `vcvtneo*`, and `{vex} vcvtneps2bf16`, across XMM/YMM widths and many displacement ranges.
- Dependencies/integration: VEX parser/encoder, width-specific memory-size checking, legacy `{vex}` prefix selection, and conversion instruction definitions.
- Integration role: regression coverage for a specialized conversion subset where instruction naming and operand sizes are easy to mis-wire.
- Risks/study notes: the file mixes scalar-broadcast-like loads and packed conversion loads; study memory operand sizes carefully because the same mnemonic family changes required load width.
