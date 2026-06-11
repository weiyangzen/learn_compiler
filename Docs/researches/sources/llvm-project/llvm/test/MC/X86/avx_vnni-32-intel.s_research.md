# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni-32-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-32-intel.s`
- Purpose: 32-bit Intel-syntax tests for VEX AVXVNNI instructions enabled by `-mattr=+avxvnni`.
- Important configuration: uses `{vex}` forms of `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`; covers XMM/YMM widths and typed memory operands.
- Dependencies/integration: feature gating via `+avxvnni`, Intel parser, VEX encoder, and width-specific displacement scaling.
- Integration role: protects the newer AVXVNNI VEX path, distinct from EVEX AVX-512 VNNI.
- Risks/study notes: this file is valuable for comparing how identical mnemonics map to VEX instead of EVEX when the feature set and spelling demand it.
