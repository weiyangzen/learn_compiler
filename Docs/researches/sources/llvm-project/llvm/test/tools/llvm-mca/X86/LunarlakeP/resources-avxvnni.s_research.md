# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-avxvnni.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-avxvnni.s`
- Purpose: covers VEX-encoded AVX VNNI dot-product instructions on Lunarlake-P: `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, and `vpdpwssds`, each in XMM/YMM register and memory forms.
- Important content: every listed instruction is modeled as one uop; register forms are latency 4 / throughput 2.00, while memory forms rise to latency 10 or 11 and throughput 2.00 or 2.33 depending on vector width.
- Integration/risk/study: this is a scheduler regression for VNNI execution rather than semantic validation. The notable pattern is uniformity: all four mnemonic families share the same Lunarlake resource shape, with vector compute on ports 15/16 and load pressure on ports 20/21/22 for memory operands.
