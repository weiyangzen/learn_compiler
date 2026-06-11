# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for VEX AVXVNNI instructions with `-mattr=+avxvnni`.
- Important configuration: includes `%rip` addressing, high GPR/index registers, XMM/YMM widths, and all four VNNI dot-product mnemonics.
- Dependencies/integration: AVXVNNI feature gating, VEX encoder, 64-bit address handling.
- Integration role: ensures the VEX AVXVNNI implementation works in 64-bit mode and does not require EVEX.
- Risks/study notes: the explicit `{vex}` marker documents intent and helps catch accidental re-routing to EVEX encodings.
