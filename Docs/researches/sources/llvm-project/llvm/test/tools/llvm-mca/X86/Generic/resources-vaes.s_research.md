# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-vaes.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-vaes.s`
- Purpose: tests VAES YMM-form instruction modeling.
- Important coverage: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`, each in register and memory-source forms.
- Visible configuration details: all register forms are `2` uops, latency `7`, throughput `1.00`; memory forms add one load uop and increase latency to `13`. Resource pressure is dominated by `SBPort5` with smaller balanced use of `SBPort0/1`.
- Dependencies/integration: depends on `llvm-mca` understanding AVX-style three-operand syntax and the generic model’s VAES scheduling entries.
- Risks/study notes: small and focused; ideal for catching changes in vector AES modeling without noise from other crypto ops.
