# Research: sources/llvm-project/llvm/test/MC/X86/avx_vaes-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vaes-att.s`
- Purpose: VEX-era AVX VAES encoding checks in AT&T syntax for YMM forms.
- Important configuration: `-triple x86_64-unknown-unknown`; tests `vaesenc`, `vaesenclast`, `vaesdec`, `vaesdeclast` with register and memory operands.
- Dependencies/integration: VEX encoding for VAES, address parsing, and instruction selection separate from the EVEX AVX-512VL VAES paths.
- Integration role: baseline regression coverage for non-EVEX AVX VAES support.
- Risks/study notes: unlike the AVX-512VL VAES file, this one has no masks or high-reg extension cases; it mainly guards the legacy encoding path.
